# gemini-web-agent 架构设计文档（定稿版）

本文档综合了 `gemini-web-acp`、`sjeon87/gemini-web-mcp`、`MCP-SuperAssistant-G`、`gemini_web_mcp`（Rust）、`gemini-browser-mcp` 与 GreasyFork 社区脚本的实测精华，确定 **`daugf2527/gemini-web-agent`** 的核心架构、模块边界与工程规范。

## 1. 总体定位与架构路线

- **目标范围**：专注 **Web Gemini (`https://gemini.google.com`)** 自动化。
- **核心路线**：**Chrome MV3 扩展（真实浏览器环境） + 本地 `127.0.0.1` WebSocket / MCP 桥接服务**。
- **核心优势**：所有对 Gemini 的网络请求均由用户本机真实 Chrome 发起（原生住宅 IP、完整 TLS/Cookie/设备指纹），避免无头浏览器特征与高频逆向 RPC 封号风险。

```text
MCP Client / CLI / 本地脚本
        │ (stdio JSON-RPC / 本地 HTTP)
        ▼
┌───────────────────────────────────────────┐
│   Local Bridge (Node >= 24, 零外部依赖)    │
│  - 127.0.0.1 RFC 6455 WS Hub + Origin校验 │
│  - Bearer Token (0600 权限)               │
│  - 多会话调度 / 断线宽限期状态对账         │
│  - 全局 429 冷却器 & 进程防孤儿退出        │
└───────────────────▲───────────────────────┘
                    │ ws://127.0.0.1:<port>/ws
┌───────────────────▼───────────────────────┐
│        Chrome MV3 Extension               │
│  [background.js]                          │
│  - chrome.alarms 保活 + pendingWsOutbox   │
│  - 6 秒极短发送阶段互斥锁（并发生成）      │
│  - 严格 URL 会话绑定（防串号漂移）         │
│  [content.js (ISOLATED World)]            │
│  - 双引擎 DOM/编辑器适配 (Quill + Lexical) │
│  - 模型/思考等级 verify-selection 切换     │
│  - 确认卡片自动点击 (Auto-Allow + 防抢焦点)│
│  - 三段超时完成态检测 & Fail-Stop 熔断     │
└───────────────────────────────────────────┘
```

## 2. 六大核心模块设计

### 模块一：本地 WS / MCP 桥接与鉴权 (`bridge/`)
- **绑定与鉴权**：仅监听 `127.0.0.1`（拒绝公网绑定）；WS 握手阶段强制校验 `Origin` 必须以 `chrome-extension://` 开头，并验证随机生成的 Bearer Token（密钥文件权限 `0600`，绝不放入扩展 `web_accessible_resources`）。
- **断线宽限期与状态对账**：WS 在回合中途瞬断时不立刻判任务失败，进入 `reconnectGraceMs`（默认 15s）宽限期；扩展重连后发送 `QUERY_TURN_STATE` 对账，若回复已在断线期间生成完毕则直接无感收尾。
- **防孤儿进程与防日志打爆**：监听 `process.stdin` 的 `end`/`close` 立即 `process.exit(0)`，避免父 MCP 客户端退出后残留僵尸进程死占端口；`uncaughtException` 内加防重入锁，遇 `EPIPE` 立即退出并限制单日志文件大小轮转。

### 模块二：MV3 保活、多标签并发与防串号 (`extension/background.js`)
- **MV3 Service Worker 保活**：使用 `chrome.alarms` 周期唤醒 + `pendingWsOutbox` 缓冲队列，防止 SW 休眠导致消息丢失。
- **6 秒极短发送阶段互斥锁**：`SEND_MUTEX_MAX_HOLD_MS = 6000`。仅在“激活标签 → 写入输入框 → 点击发送”阶段持锁，一旦 Content Script 回报 `TURN_STAGE = 'submitted'` 立刻释放锁，让多个 Gemini 标签页在生成阶段真正并发运行。
- **严格会话 URL 绑定**：记录每个受管标签页绑定的会话 URL，仅允许新建对话首次提交时的 `/app` → `/app/<id>` 合法迁移；任何其他静默跳转立即上报 `TAB_CONVERSATION_DRIFT` 中止回合，防止内容发错对话。

### 模块三：双引擎 DOM 与编辑器适配 (`extension/content.js`)
- **隔离注入**：仅运行在 Chrome 默认 `ISOLATED` 世界，绝不向 `MAIN` 世界注入伪造 `keep-awake` 等污染原生函数的脚本；首行跳过 `location.pathname.startsWith('/_/')`，避开 Google 内部隐藏 iframe（如 `/_/bscframe`）。
- **双前端架构统一抽象**：同时兼容老版 Angular + Quill 与新版灰度推送的 React/Base UI + Lexical 胶囊页：
  - 用户消息：`user-query, section[data-test-id="user-query"]`
  - 模型回复：`model-response, section[data-test-id="model-response"]`（优先读取 `data-model-response-turn-id`）
  - 支持 `selectorOverrides` 动态热更新，无需重打包即可应对页面微调。
- **编辑器分策略写入与防重复粘贴**：写入前判定编辑器类型（`lexical-paste` / `quill-block` / `native-value` / `plain-contenteditable`）；Lexical 编辑器通过 `WeakMap<HTMLElement, PendingWrite>` 追踪慢粘贴状态，重试时等待或复用已有写入，绝不派发二次回退写入导致内容翻倍。

### 模块四：模型与思考等级切换
- **标准化意图枚举**：模型统一抽象为 `auto | fast | thinking | pro | deep_think`，思考等级抽象为 `off | minimal | low | medium | high | xhigh | auto`。
- **先校验再操作**：执行前先读取输入区模型按钮当前文本（严格限定输入区容器并排除侧边栏历史对话容器，过滤 `MAT-ICON`/`SVG` 噪点），已匹配则直接跳过菜单，避免多轮对话重复开菜单失败。
- **拟人菜单交互**：针对新版 `gem-mode-menu` 刚挂载偶发点击失灵，支持最多 3 次点击重试；子菜单项派发 `PointerEvent('pointerdown', ...)` 序列；关闭菜单只发 1 次 `Escape` 等待 `800ms` 或点击 `.cdk-overlay-backdrop`。

### 模块五：确认卡片全自动点击（Auto-Allow）
为保障无人值守工作流连续运行，内置受控的确认卡片自动点击机制：
- **精准作用域**：仅扫描明确匹配确认/授权操作卡片的可见按钮（如 Allow / Confirm / Continue / 允许 / 确认），排除危险操作黑名单（如删除账号、清空全部历史等）。
- **防抢焦点与防连点**：内置 `pauseWhileTyping`（检测到用户正在输入框打字时暂停自动点击）、同一卡片节点 `WeakSet` 去重与冷却防抖（`cooldownMs`），每次自动点击向 Bridge 上报审计事件（按钮文本、时间戳、会话 ID），并支持通过配置随时开关。

### 模块六：三段超时检测与 Fail-Stop 风控熔断
- **限定最新一轮完成态检测**：所有 `aria-busy="true"` 与流式节点查询均严格限定在最新一个 `model-response` 容器内，避开历史轮次残留脏属性导致的死等。
- **三段超时防黑洞**：
  1. **首字节/首信号超时**（默认 45s）：防止页面停在 `PENDING-RESPONSE` 且 `Stop` 按钮可见时无限重置空闲计时器。
  2. **流式静默防抖**（3s）：正文与思考区连续 3 秒无变化且停止按钮消失即判完成。
  3. **按模型动态总超时**：常规模型 3 分钟（`180_000ms`），深度思考 / Deep Think 自动拉长至 10 分钟（`600_000ms`）。
- **Fail-Stop 强熔断**：
  - 检出 `accounts.google.com` 登录跳转、`recaptcha` / `hcaptcha` / Turnstile 验证码，立即中止并上报 `AUTH_REQUIRED` / `CHALLENGE_DETECTED`，绝不盲目重试。
  - 检出真实 `429` / `/sorry/` 页面级限流提示组件时，立即触发全局指数退避冷却；**严禁扫描回复正文文本**，避免 Gemini 分析用户日志里的 "429" 被误判为限流。
  - 启动前检测 `.is-mobile` 布局并给出缩放告警；连续任务之间叠加随机抖动延迟，杜绝固定秒数机械节奏。

## 3. 分阶段实施路线

- **Phase 1（当前阶段）**：零外部依赖 Node 24 本地 WS/MCP 桥接服务 + MV3 扩展核心骨架（鉴权、6s 发送互斥锁、双引擎写入、Auto-Allow 确认卡、多轮完成态检测、熔断器）+ 完整自动化单元测试。
- **Phase 2**：Chrome 实机联调、真机 `/usage` 额度抓取与 SQLite 本地任务账本、侧边栏状态浮窗与 `selectorOverrides` 热更新面板。
- **Phase 3**：多账号 Profile 隔离调度、附件上传链路与协议漂移 CI 巡检。

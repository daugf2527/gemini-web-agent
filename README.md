# Gemini 网页端 MV3 自动化蓝图与方案对比

使用 Chrome Manifest V3 开发者模式未打包扩展改造普通网页对话，并评估其与官方 Task Mode、Gemini API 云端定时及 Google Antigravity 的工程边界。

## 选型结论：零费用还是真 24/7

- **零 API 成本（选 Chrome MV3 扩展）**：适合已有网页订阅、允许桌面端常开、以低频队列和个人辅助为主的场景。代价是 DOM 脆弱和账号风控。
- **真 24/7 稳定（选 API + 云端定时）**：需要关机不断跑、严格 SLA、可编程重试或生产级工具调用时，直接走官方 API 或 Task Mode，不要在网页端硬扛。

**核心约束指标**：`chrome.alarms` 最短周期 **≥ 1 min**；复用网页订阅额外 API 费 **0**；遇验证码或限流 **Fail-Stop 立即熔断**。

## MV3 扩展三层架构

### 1. Background Service Worker（后台调度）

- **调度器**：仅用 `chrome.alarms` 触发定时任务（间隔 ≥ 1 分钟），不写任何内存 `setInterval`。
- **状态机与队列**：全部任务队列、游标、重试计数和运行历史持久化到 `chrome.storage.local`。
- **标签页管理**：按绑定的会话 URL 定位或拉起 `gemini.google.com` 标签页，等待 `status === 'complete'` 再注入指令。
- **通知与熔断**：完成、超时或异常时发 `chrome.notifications`；触发熔断器后锁定队列为 `HALTED`，等待人工确认。

> **关键权限**：`alarms`、`storage`、`tabs`、`notifications`、`sidePanel`

### 2. Content Script 适配器（页面执行）

- **模型与思考等级切换**：打开模型菜单，按配置匹配主标签与子标签，自动切到目标模型及 thinking level。
- **提示词注入与发送**：定位富文本输入框，派发输入事件确保框架感知变更，再触发发送按钮。
- **完成检测**：结合 `MutationObserver` 与低频轮询监听停止按钮消失、回复容器稳定及文本不再增长。
- **异常检测与提取**：实时扫描验证码、登录弹窗、额度耗尽和异常流量文案；正常完成后提取最新回复 DOM 并回传后台。

> **匹配范围**：`https://gemini.google.com/*`，仅在目标标签注入

### 3. Side Panel UI（控制界面）

- **会话绑定**：登记或读取当前标签页的固定对话 URL，避免任务发错上下文。
- **计划与规则**：配置 cron/间隔表达式、可复用 Prompt 模板以及关键词触发规则。
- **人工干预**：提供 Start / Pause / Stop 按钮，与熔断状态联动展示。
- **历史与日志**：按时间倒序读取 `chrome.storage.local` 中的执行结果、耗时、错误码和提取摘要。

> **交互原则**：状态单一来源在后台存储，面板仅发消息命令并订阅存储变更。

## 抗脆弱设计与核心工程约束

### 选择器与业务逻辑解耦

不要把 CSS 选择器或菜单文案硬编码在注入脚本里。单独抽出一层热更新配置，按优先级数组做回退匹配（语义属性 → 稳定角色 → 多语言标签/子标签）。Gemini 调整模型菜单文案时，只改配置不改主流程。

```json
{
  "version": "2026.12.1",
  "input": ["rich-textarea div[contenteditable='true']", "[role='textbox']"],
  "sendBtn": ["button[aria-label*='Send']", "button[aria-label*='发送']"],
  "stopBtn": ["button[aria-label*='Stop']", "button[aria-label*='停止']"],
  "modelMenuTrigger": ["[data-test-id='model-selector']", "button.model-picker"],
  "errorSignals": ["CAPTCHA", "unusual traffic", "Sign in", "quota", "已达上限"]
}
```

### MV3 Service Worker 休眠兼容

Chrome 会在约 30 秒无事件后回收 Service Worker，任何内存变量、`setTimeout` 或长连接都会丢失。每一步状态转换都先落盘 `chrome.storage.local`，唤醒时先恢复任务状态再继续。

后台定时器一律走 `chrome.alarms`（最短 1 分钟），且不能依赖高频轮询。生成过程中的秒级等待交给 Content Script 内的 `MutationObserver` 完成，结束后用一次性消息通知后台。

### Fail-Stop 熔断规则（不做反检测）

遇到以下任一信号时，立即停止发送、标记队列 `HALTED`、弹出桌面通知并保留现场日志：

- 出现 CAPTCHA 或人机校验页面
- 会话失效、跳回登录页或要求重新验证
- 配额耗尽、触发速率限制或提示异常流量

不要集成指纹伪装、隐身补丁或自动过验证码脚本。那会显著放大封号风险，也违背可维护边界。

## 可直接 Fork 的开源组件

- [sanke08/Prompt-Queue](https://github.com/sanke08/Prompt-Queue)（核心骨架）：Side Panel 队列、对话 URL 绑定、Prompt 注入和生成完成轮询，最适合作为 Phase 1 底座。
- [fo0/gemini-model-picker-chrome](https://github.com/fo0/gemini-model-picker-chrome)（模型切换）：后台驱动的模型与思考等级（thinking level）自动选择实现。
- [0xCosmosly/default-neon-high](https://github.com/0xCosmosly/default-neon-high)（选择器逻辑）：面向模型与思考等级的 userscript 选择器写法，可抽出放进热更新配置层。
- [gemini-default-model-setter](https://greasyfork.org/en/scripts/578088-gemini-default-model-setter)（子菜单适配）：处理带子菜单层级的 thinking level 切换，参考它对异步展开菜单的等待逻辑。
- [yeahhe365/Gemini-Nexus](https://github.com/yeahhe365/Gemini-Nexus)（MCP 参考）：展示如何在 Chrome 扩展内桥接外部 MCP 工具调用，适合 Phase 3 演进参考。
- [athm793/Gemini-Bulk-Studio](https://github.com/athm793/Gemini-Bulk-Studio)（风控先例）：提供清晰的 fail-stop 熔断设计先例，并明确警示 Google 服务条款下的自动化风险。

## 三阶段落地路线

1. **Phase 1：1 个周末做出 MVP** — Fork Prompt-Queue 并接入 `selectors.json` 配置层。跑通绑定 URL、自动注入发送、`MutationObserver` 检测完成和提取回复 DOM 这条最小闭环，支持手动 Start / Pause / Stop。
2. **Phase 2：定时调度与熔断通知** — 把队列状态完全迁入 `chrome.storage.local`，接入 `chrome.alarms` 做定时唤醒，补上异常关键词扫描、`HALTED` 熔断状态机与 `chrome.notifications` 桌面告警。
3. **Phase 3：多标签与 MCP/Webhook 桥接** — 引入多会话标签并发控制（默认串行限速，避免并发触发风控），参考 Gemini-Nexus 通过本地桥接进程或 Webhook 对接外部 MCP 工具与日志落库。

## 四类自动化方案横向对比

| 方案 | 模型控制与 24/7 离线 | MCP 支持与维护负担 | 成本与 ToS/账号风险 |
| :--- | :--- | :--- | :--- |
| **Chrome MV3 网页自动化** | 依赖 DOM 选择器切模型/思考等级；仅桌面开机联网时可用，无离线 24/7。 | 原生无 MCP，需自行桥接（如本地服务）；DOM 一改即挂，维护负担高。 | 0 额外 API 费（复用网页订阅）；存在明确 ToS 与限流/封号风险。 |
| **Gemini 官方 Task Mode** | 使用官方预设任务能力；云端托管支持离线定时运行。 | 受限于官方生态集成范围；零 DOM 维护，负担低。 | 包含在对应订阅配额内；合规，无自动化封号风险。 |
| **Gemini API + 云端定时** | 精确指定 gemini-4-carbon / gemini-4-neon / gemini-helium 及参数；云端 cron/serverless 真正 24/7。 | 代码原生支持函数调用与 MCP 协议；接口契约稳定，维护负担低至中。 | 按 token 计费；完全合规，支持企业级重试与监控。 |
| **Google Antigravity** | 面向开发与多 Agent 编排的模型控制；依赖运行环境（本机/受控工作站）是否在线。 | 原生面向工具链与 MCP 工作流；维护重点在流程编排而非 DOM 适配。 | 按订阅配额消耗；官方产品路径，合规风险极低。 |

## 上线前必须接受的限制

- **宿主机必须常开联网**：浏览器扩展随 Chrome 生命周期运行，电脑休眠、断网、锁屏挂起标签或关机都会让定时任务停摆。
- **DOM 天然脆弱**：`gemini.google.com` 的类名、菜单文案和子菜单动画随时可能改版，即便做了配置解耦，仍需定期人工巡检。
- **Google ToS 与账号风险**：自动化驱动网页版 Gemini 存在违反服务条款及触发风控的风险。建议从低频、保守间隔起步，保留人工审核；涉及关键业务或需要 24/7 无人值守的任务，直接迁移到 Gemini API 或官方 Task Mode。

## Sources

1. https://github.com/sanke08/Prompt-Queue
2. https://github.com/fo0/gemini-model-picker-chrome
3. https://github.com/0xCosmosly/default-neon-high
4. https://greasyfork.org/en/scripts/578088-gemini-default-model-setter
5. https://github.com/yeahhe365/Gemini-Nexus
6. https://github.com/athm793/Gemini-Bulk-Studio

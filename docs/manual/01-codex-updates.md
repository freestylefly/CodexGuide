---
description: "近期 Codex 更新中文摘要，依据 OpenAI 官方 ChatGPT & Codex changelog 自 2025 年起整理，包含月份导航、官方原文链接和最后核对日期。"
---

::: tip 最后核对
官方资料最后核对日期：2026-12-24。本文依据 [OpenAI ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog) 整理，仅摘要其中与 Codex 直接相关的更新，不代表对合并更新流的逐项翻译；功能开放范围、账号计划、地区限制、模型可用性与版本号，请以官方原文为准。
:::

# 近期Codex更新


本页用于快速了解 Codex 近期变化，涵盖桌面 App、移动端、CLI、模型、插件、权限与远程控制等内容。为保持阅读清晰，本文自 2025 年起整理，并不逐项搬运官方 GitHub PR 清单。

<div class="codex-update-layout">
<nav class="codex-update-months" aria-label="2026 年 Codex 更新月份导航">
  <a href="#december-2026">2026 年 12 月</a>
  <a href="#november-2026">2026 年 11 月</a>
  <a href="#october-2026">2026 年 10 月</a>
  <a href="#september-2026">2026 年 9 月</a>
  <a href="#august-2026">2026 年 8 月</a>
  <a href="#july-2026">2026 年 7 月</a>
  <a href="#june-2026">2026 年 6 月</a>
  <a href="#may-2026">2026 年 5 月</a>
  <a href="#april-2026">2026 年 4 月</a>
  <a href="#march-2026">2026 年 3 月</a>
  <a href="#february-2026">2026 年 2 月</a>
  <a href="#january-2026">2026 年 1 月</a>
  <a href="#december-2025">2025 年 12 月</a>
  <a href="#november-2025">2025 年 11 月</a>
  <a href="#october-2025">2025 年 10 月</a>
  <a href="#september-2025">2025 年 9 月</a>
  <a href="#august-2025">2025 年 8 月</a>
  <a href="#june-2025">2025 年 6 月</a>
  <a href="#may-2025">2025 年 5 月</a>
</nav>

<div class="codex-update-content">

<h2 id="december-2026">2026 年 12 月</h2>

[官方原文：December 2026](https://learn.chatgpt.com/docs/changelog#month-2026-12)

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-23</p>

### Codex CLI <span class="codex-update-version">0.180.0</span>

`codex exec` 与 `codex review` 新增 `--effort` 设置推理强度，本地运行同时支持 `--verbosity` 与 `--reasoning-summary`；本地 `codex exec` 也可直接控制 service tier、approval reviewer、web search 与 memory reads。符合条件的 `workspace-write` 会话默认启用自动审批审查，同时继续尊重显式配置与托管策略。

Codex 现可在 TUI 和 `codex exec` 中持续跟踪长耗时 MCP 任务并显示实时进度；turn 运行期间也可新建会话、按名称或 ID 恢复 thread 或打开设置。分屏视图两端均可打开文件链接，本地文档与媒体交由桌面应用打开，源码位置留在侧边栏。本轮还修复了 `/export` 漏导未加载消息、Cloud 断线重连避免重复发送、自动上下文压缩计入待发送文本、Windows 外部编辑器按键异常、RTL 排版以及 Linux 沙盒符号链接与挂载点权限问题，并默认启用轮转 TUI 诊断日志。

[官方原文：Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-17</p>

### Codex CLI <span class="codex-update-version">0.179.0</span>

新增 `Ctrl+X` 后按 `o` 隐藏双侧边栏以专注对话（不丢失草稿）；选择模式支持 Vim 风格移动复制对话文本，并可按 `Enter` 打开链接。Agents overview 支持置顶 Cloud 任务；macOS 与 Linux 的 TUI 侧边栏支持打开并在文件管理器中定位文件；分组记录可展开查看单条命令；`/mcp login` 支持自动补全 MCP server 名称。

安全与稳定性方面，无沙盒重试受限命令需重新单独审批，符号链接访问目录时保持只读沙盒限制，临时 HTTP 启动失败的 MCP 工具会在后续 turn 自动恢复；同时修复 WSL 仅 PNG 剪贴板图片粘贴、Cloud 断线重连重复或残缺回复等问题，并为 Linux ARM64 内置静态链接 ripgrep、跨模型请求复用 HTTP 连接。

[官方原文：Codex CLI 0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-15</p>

### Codex CLI <span class="codex-update-version">0.178.0</span>

未显式配置模型的符合条件个人与企业账号新建对话默认使用 GPT-6.3 Astra，并可通过“Try in this thread”仅在当前会话切换。受支持对话中可单独运行 `/goal` 后再发送任务，使用 `/persistent` 开关 Persistent mode，并用 `Tab` 引导正在运行或休眠中的当前 turn。

Windows 用户可通过实验性 `/agents` 打开 Cloud 对话，在 Cloud 对话中输入 `$` 选择上传技能、内置技能或已安装插件技能。本地对话可直接从 `/statusline` 选择自定义 MCP 状态栏；`/status` 显示受支持 provider 与网关的月度消费并在达到 70% 与 85% 限额时提醒；`codex exec --json` 补齐工具调用、hook 提示、子 agent 活动和警告标识。修复项涵盖切换/恢复/分叉会话的权限与目录保留、Cloud 重连消息恢复、沙盒工作区元数据只读保护，以及 Unix 关闭时清理残留本地 MCP 子进程。

[官方原文：Codex CLI 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-14</p>

### Chat 与 Work 合并，macOS 桌面端推出 Skydive

ChatGPT 将原 Chat 与 Work 合并为统一对话入口，用户可在同一对话中完成提问、建站、云端文件编辑与内置浏览器操作，既可从 Instant 自动切换至更高推理，也可手动调节推理档位；**Codex 在桌面端仍保持独立**。该更新面向 Web、桌面端与移动端的 Plus、Pro 和 Business 用户逐步推出（Enterprise 从 beta 起步并由管理员分配角色权限）。在 Plus、Pro 和 Business 计划下，ChatGPT 与 Codex 现共享用量额度，Instant 文本回复不计入该额度，但自动升档至更高推理或生成图片会计入。

同日，ChatGPT macOS 桌面端推出 **Skydive**，支持通过语音或文字控制 Mac，并在任务执行过程中持续开口实时引导点击、输入和滚动。

[官方原文：Chat 与 Work 合并](https://learn.chatgpt.com/docs/whats-new/chat-and-work) · [Changelog 说明](https://learn.chatgpt.com/docs/changelog#codex-2026-12-14-chat-and-work) · [Skydive](https://learn.chatgpt.com/docs/changelog#codex-2026-12-14-skydive)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-11</p>

### GPT-6.3 Astra 与 Persistent mode 登陆 Codex

GPT-6.3 Astra 在 ChatGPT、Codex 和 Responses API（`gpt-6.3-astra`）推出，重点强化软件工程、界面设计、复杂分析与原生音视频理解能力，可直接观看视频或聆听录音以验证并改进构建结果。

同步推出 **Persistent mode**：在桌面端 Codex 中选择 GPT-6.3 Astra 并点击推理滑块旁的 `∞` 按钮后，模型可围绕单个复杂请求持续工作数小时（Responses API 中的 persistent reasoning beta 最长支持 24 小时），自主检查进度并多路径试错，但会消耗显著更多 token。同日发布的 Codex CLI `0.177.3` 也将 GPT-6.3 Astra 设为内置目录默认模型，并支持 Amazon Bedrock 与 Google Cloud Vertex AI（隐藏两平台不支持的 Persistent 或 Fast 选项）。

[官方原文：GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) · [Codex CLI 0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-11</p>

### Codex CLI <span class="codex-update-version">0.177.0</span>

Cloud 对话支持使用 `/plugins` 搜索已安装的 ChatGPT 插件并通过自动补全提及；在对话、side chat 与 Command Center 任务之间切换时，保留实时输出和编辑状态。Vim 模式加入数字计数（如 `3w`、`2dd`）与 `P`、`X`、`S` 键位；Dot 对话可展示自动化审查卡片与任务状态；支持复用现有凭据经托管网关导出 OpenTelemetry 信号。

修复项包括确保自动压缩期间发送的 steering 消息送达下一轮请求、重提提示时保留插件提及、慢环境下项目指令加载超时放宽至 5 分钟、防止 hook 控制的 shell/patch 参数泄露到模型元数据，以及恢复 worker 时保留工作区元数据沙盒保护。同日及次日另发布 `0.176.1 / 0.177.1 / 0.177.3 / 0.177.4` 维护与目录更新补丁。

[官方原文：Codex CLI 0.177.0](https://github.com/openai/codex/releases/tag/rust-v0.177.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-10</p>

### Codex app 与 iOS 更新 <span class="codex-update-version">26.1209 / 1.2026.336</span>

桌面端 26.1209 在侧边栏 Projects 菜单新增“全部折叠项目”，在 Code Review 中加入 Recents 历史记录和“默认折叠测试文件”开关，草稿选中文本粘贴 URL 可直接转为链接，并改进未完成 PR 评论草稿保留、未保存页面离开提示、Windows/Linux 西里尔键盘布局终端复制粘贴、steering 失败回队列与 worktree 完整性校验。

iOS 端 1.2026.336 为 Cloud 任务和登录 ChatGPT 的配对电脑新增朗读（Read Aloud），支持从文件查看器直接分享文件，以及在环境选择器中搜索 Cloud 电脑与已保存环境；同时优化断线重连后的消息保序、无保存环境附加图片与配对主机 worktree 变更角标统计。

[官方原文：Codex app 26.1209](https://learn.chatgpt.com/docs/changelog#codex-2026-12-10-app) · [ChatGPT for iOS 1.2026.336](https://learn.chatgpt.com/docs/changelog#codex-2026-12-10-mobile)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-09</p>

### Codex CLI <span class="codex-update-version">0.175.0</span>

新增 `codex exec --cloud` 用于在脚本中运行或恢复 Cloud 任务并以 JSON 流式输出结果，同时正式移除旧版 `codex cloud` 与 `codex apply` 命令。`/diff` 在子目录执行时也会展示整个 worktree 的暂存、未暂存与未跟踪变更；`config.toml` 新增 `tui.max_conversation_width` 控制宽屏对话宽度；支持 Unicode 快捷键、`/status` 展示自定义 provider 限流，以及 Agent Plugins 在 `plugin.json` 中声明 hooks。

本轮同时弃用 `-c` / `--config` 并限制其仅用于旧配置键（建议使用专用参数或 `config.toml`），并修复 WSL 剪贴板图片加载卡顿、非 ASCII 键盘 `Ctrl+C`/`Ctrl+D`、`--add-dir` 目录保留与 `--approve-for-me` 跨会话串用等问题。

[官方原文：Codex CLI 0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-08 / 2026-12-04</p>

### Codex app <span class="codex-update-version">26.1204 / 26.1201</span>

26.1204（12 月 8 日推送至 macOS 与 Linux，Windows 随后通过 Microsoft Store 推送）支持在 PR 评论中查看并复制审阅者建议替换或删除的代码行，支持从 SSH 项目文件的 Open 菜单直接下载副本到本地，并在自动审查因多次拒绝中止时展示最后拦截动作及原因；企业管理员可通过受管配置禁用本地 Codex 会话、桌面 pets 或仅禁止创建 pet。

26.1201 新增草稿拼写检查开关与按站点记住浏览器下载许可，并改进集成终端回滚位置保持、worktree 恢复进度提示、fork 到新 worktree 时避免复制嵌套 worktree，以及修复 Windows 使用 WSL profile 无法启动的问题。

[官方原文：Codex app 26.1204](https://learn.chatgpt.com/docs/changelog#codex-2026-12-08-app) · [Codex app 26.1201](https://learn.chatgpt.com/docs/changelog#codex-2026-12-04-app)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-04</p>

### Codex CLI <span class="codex-update-version">0.174.0</span>

新增 `codex --cloud` 与 `codex resume --cloud` 直接在终端启动或恢复 Cloud 对话，支持 `--env <ENV_ID>` 并按项目记忆所选环境。Agent Command Center 合并展示本地与 Cloud 任务，开启 `features.tui_workspace` 后可在宽屏终端并排停靠任务列表；`/diff` 支持侧边并排查看，打开文件引用会高亮完整行范围，受支持终端还可直接在回复中预览本地 Markdown 图片。

`/config` 新增推理摘要模式（Auto / Concise / Detailed / None）；终端登录默认提供 Google Cloud Vertex AI 与自定义网关引导设置；`/status` 升级为标签页报告并支持复制单项或全部信息。本轮还修复了 Cloud 长对话断线恢复（支持 `Ctrl+R`）、Linux/Windows 符号链接沙盒限制、`codex exec` 审批继承、多行粘贴防误提交和 RTL 混排显示；远程插件安装开始校验压缩包摘要与签名，内置 ripgrep 升级至 16.0.0。

[官方原文：Codex CLI 0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-02</p>

### GPT-5.6 Sol 与 GPT-5.6 Terra 在 Codex 中退役

自 2026-12-02 起，Codex 对大多数用户从模型选择器中移除了 GPT-5.6 Sol 与 GPT-5.6 Terra。用户可先继续在已有会话中工作；自 **2026-12-23** 起，在受影响会话中发送新消息时，Codex 将自动切换至替代模型：

- `GPT-5.6 Sol` → `GPT-6.2 Sol`
- `GPT-5.6 Terra` → `GPT-6.1 Terra`

[官方原文：GPT-5.6 退役说明](https://learn.chatgpt.com/docs/changelog#codex-2026-12-02-gpt-56-retirement) · [模型迁移参考](https://learn.chatgpt.com/docs/models#gpt-56-sol-and-terra-retirement)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-02</p>

### Codex CLI <span class="codex-update-version">0.173.0</span>

自定义状态栏支持左、中、右对齐或平铺展开；终端 Markdown 增强 Mermaid 流程图箭头多行标签及部分数学公式渲染；默认共享 MCP 连接并兼容要求以 `initialize` 作为首个请求的旧版 MCP server。受支持的同步命令与 MCP 工具 hook 可设置 `onFailure = block`，在 `PreToolUse` 检查失败时阻止工具执行；管理员可通过 `features.daemon_updates = false` 禁止自动与手动守护进程更新；省略 `config_server.oauth` 时会自动发现配置服务器的 OAuth 端点。

修复项涵盖磁盘文件替换后侧边栏预览自动刷新、粘贴图片路径自动生成私有副本、Agents overview 实时同步 Cloud 状态、重载配置即时生效审批与 Guardian 策略、WebSocket 拒收原因上报，以及精简 npm 包体积。

[官方原文：Codex CLI 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-12-01</p>

### Codex app 与 iOS 更新 <span class="codex-update-version">26.1123 / 1.2026.328</span>

桌面端 26.1123 支持在 Code Review 中查看、搜索并增删 GitHub PR 标签，支持自定义标签页和会话的数字导航快捷键，并在 macOS 与 Windows 上新增“空闲时自动更新应用”选项；12 月 2 日更新使 dot Activity 面板支持按天分组、状态筛选和隐藏定时任务，同时改进回复生成中搜索历史消息与 Review 刷新失败保留旧 diff。

iOS 端 1.2026.328 支持在可用环境下创建与编辑 Codex Cloud 环境，Cloud side chat 可持久化保存并重开，Ask Codex 快捷指令支持选择模型与项目；同时优化任务链接直接在 App 内打开、手动配对键盘显示及置顶列表状态同步。

[官方原文：Codex app 26.1123](https://learn.chatgpt.com/docs/changelog#codex-2026-12-01-app) · [ChatGPT for iOS 1.2026.328](https://learn.chatgpt.com/docs/changelog#codex-2026-12-01-mobile)（核对日期：2026-12-24）

</article>

<h2 id="november-2026">2026 年 11 月</h2>

[官方原文：November 2026](https://learn.chatgpt.com/docs/changelog#month-2026-11)

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-25 / 2026-11-23</p>

### Codex app 与 iOS 更新 <span class="codex-update-version">26.1120 / 1.2026.321</span>

桌面端 26.1120 支持将 CSV 文件直接预览为表格并在同一标签页切换源码编辑，打开新 Markdown 文件时会记住上次选择的源码或预览模式；修复 Windows 长路径分支审查统计、含大体积内嵌媒体的 HTML 预览问题，11 月 24 日更新保证本地会话即使被安全检查中止，steering 消息仍保持可见且顺序正确。

iOS 端 1.2026.321 允许配置 Recents 显示全部会话、仅本机发起会话或不显示，支持直接复制任务消息中的链接，并改进下拉刷新速度、置顶与自定义分组排序、Cloud 重复提示及设备旋转后的任务定位。

[官方原文：ChatGPT for iOS 1.2026.321](https://learn.chatgpt.com/docs/changelog#codex-2026-11-25-mobile) · [Codex app 26.1120](https://learn.chatgpt.com/docs/changelog#codex-2026-11-23-app)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-24</p>

### Codex CLI <span class="codex-update-version">0.172.0</span>

支持从搜索结果与对话记录直接跟随 thread 链接打开已保存会话及嵌套子 agent；受支持的斜杠命令新增 `Tab` 参数补全（如 `/mcp lo` 补全为 `/mcp login`）；agent command center 支持用 `Shift+Up` / `Shift+Down` 在任务组间跳转。带缓存工具列表的可选 stdio MCP server 默认在首次调用工具时按需启动；`config.toml` 支持为单个已连接 app 工具设置 approval reviewer；app-server 客户端在设置或登录时可选择 Amazon Bedrock Runtime。

本轮还修复了 `codex exec resume` 保留沙盒权限与工作目录、跨操作系统远程会话路径一致性、流式响应立即上报 provider 错误与 API 消费限额、中断父 turn 时保留子 agent 排队回复以及 Cloud 延迟回复就地更新；Code Mode 全面改用 gRPC。

[官方原文：Codex CLI 0.172.0](https://github.com/openai/codex/releases/tag/rust-v0.172.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-20</p>

### Codex CLI <span class="codex-update-version">0.171.0</span>

模型目录新增 GPT-6.2 Sol 与 GPT-6.2 Astra，并将 Sol 设为目录默认项。默认启用 TUI workspace，可在主对话旁并排打开可搜索的文档预览、图片预览和子 agent 记录。

非 Vim 输入框新增可配置的撤销/重做快捷键（支持恢复附件与大段粘贴）；新增 `codex exec --remote <ADDR>` 在现有 app server 上启动或恢复非交互会话；新增 `/rc` 与 `/remote` 在终端管理本地远程控制并展示配对码；开启 `tui_extensions_statusline` 后可通过 `/statusline` 选择或编写自定义 MCP 状态栏。同时修复切换会话丢失草稿/排队消息、切换目录丢失权限配置、聚合 diff 丢失早期改动及企业 MCP 无 refresh token 登录等问题。

[官方原文：Codex CLI 0.171.0](https://github.com/openai/codex/releases/tag/rust-v0.171.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-19 / 2026-11-18</p>

### Codex app、iOS 与 CLI 更新 <span class="codex-update-version">26.1117 / 1.2026.314 / 0.170.0</span>

桌面端 26.1117 支持在文件查看器中直接浏览 ZIP 压缩包目录并免解压预览 PDF 与图片；11 月 20 日更新修复长本地会话运行期间近期活动消失的问题。

iOS 端 1.2026.314（含 1.2026.315 性能优化）支持在兼容配对电脑上持久化保存并重开 side chat，推出可切换 Cloud 或配对电脑项目的新项目选择器，支持按代码块和 diff 切换自动换行，并在 iPad 上支持 `Command + N` 新建任务。CLI 0.170.0 在 TUI 中加入实时语音通话的 WebRTC 协商、OpenTelemetry HTTP exporter 自动刷新认证头与跨环境同名 MCP server 实验支持，并修复超大 WebSocket 请求回退 HTTP、MCP OAuth 竞态、Cloud 自动重连恢复及 Windows 沙盒权限保留。

[官方原文：Codex app 26.1117](https://learn.chatgpt.com/docs/changelog#codex-2026-11-19-app) · [ChatGPT for iOS 1.2026.314](https://learn.chatgpt.com/docs/changelog#codex-2026-11-18-mobile) · [Codex CLI 0.170.0](https://github.com/openai/codex/releases/tag/rust-v0.170.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-17</p>

### Work 与 Codex 新增 <span class="codex-update-version">GPT-6.2 Astra / Sol</span>

GPT-6.2 Astra 与 GPT-6.2 Sol 正式登陆 ChatGPT Work、Codex 与 Responses API。Astra 适合跨服务排查缺陷、复杂代码改动验证与按模板生成汇报幻灯片等高难度项目；Sol 适合日常编码、写作与多步骤工作流，在相同付费计划下可完成比 GPT-6.1 Sol 更多的任务。

Codex 与 Work 共享用量额度。Pro $200 订阅用户可在 Ultrafast 模式下使用 GPT-6.2 Sol；Pro $500 订阅用户以及由管理员开启后的符合条件 Enterprise / Edu 工作区，可将 GPT-6.2 Sol 与 GPT-6.2 Astra 均用于 Ultrafast 模式。

[官方原文：GPT-6.2 更新说明](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol) · [Changelog 公告](https://learn.chatgpt.com/docs/changelog#codex-gpt-62-astra)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-13</p>

### Codex CLI <span class="codex-update-version">0.169.0 / 0.168.0</span>

0.169.0 为可选终端 workspace 加入多标签页 side chat 并支持重启后重开；agent command center 支持按名称、提示预览或工作目录搜索历史任务；全屏记录支持开启“Collapse turn details”折叠已完成活动；支持在终端内直接增改自定义模型 provider 与通过设备码登录网关；诊断报告编辑器新增 `Ctrl+S` 本地保存 ZIP；macOS/Linux 可选 Cloud 连接支持发图、选模型及归档/恢复会话；`codex exec` 在未信任目录保持禁用项目配置与 MCP，需显式传入 `--trust` 保存信任。

0.168.0 新增 `Sessions → Model providers` 设置新建会话默认 provider，推出 `features.tui_workspace` 并排 side chat（支持拖拽分栏与 `leader z` 缩放），支持为音频模型附加录音、开启 `features.image_generation_animation` 生成或编辑动图 GIF、在 tmux（Ghostty/Kitty）中显示图片预览与 pets，并新增 `osc777` 终端通知及按登录账号过滤本地历史。

[官方原文：Codex CLI 0.169.0](https://github.com/openai/codex/releases/tag/rust-v0.169.0) · [Codex CLI 0.168.0](https://github.com/openai/codex/releases/tag/rust-v0.168.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-12 / 2026-11-10</p>

### Codex app 与 iOS 更新 <span class="codex-update-version">26.1111 / 26.1106 / 1.2026.307</span>

桌面端 26.1111（含 11 月 17/18 日更新）为本地会话标题菜单新增 fork 选项（Git 项目可直接 fork 至新 worktree），并为受支持 AWS 区域的 Amazon Bedrock 模型选择器加入 GPT-6.2 Sol 与 GPT-6.2 Astra，同时修复 `$` 价格与链接误渲染为数学公式和富文本复制丢格式的问题。26.1106 支持应用退出或崩溃重开后自动恢复过去 24 小时内同账号的本地中断会话，并修复切换账号导致侧边栏项目和置顶任务消失的问题。

iOS 端 1.2026.307 支持在全屏输入框粘贴图片与文件并打开已发送附件，Windows 主机目录选择器支持切换磁盘驱动器，支持语音听写批注，并改进运行中 Cloud 任务消息保活、展开命令卡输出、iPad/iPhone Duo 键盘工具栏与无摄像头手动配对。

[官方原文：Codex app 26.1111](https://learn.chatgpt.com/docs/changelog#codex-2026-11-12-app) · [Codex app 26.1106](https://learn.chatgpt.com/docs/changelog#codex-2026-11-10-app) · [ChatGPT for iOS 1.2026.307](https://learn.chatgpt.com/docs/changelog#codex-2026-11-10-mobile)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-11 / 2026-11-06</p>

### Codex CLI <span class="codex-update-version">0.167.2 / 0.167.0</span>

0.167.0 新增 `codex agents --no-daemon` 打开 agent command center，并在会话选择器中标记未读结果、支持跨后端切换并保留草稿；支持撰写时预览本地图片附件与点击记录路径查看图片；登录页“Sign in another way”汇总 API key 与云端 provider（新增 `gcp_setup_wizard`）；`/experimental` 支持启用 macOS/Windows 系统代理；审批提示展开时可直接查看 patch 详情。修复项包括切换 provider 后仍可查看历史会话、`Ctrl+L` 清屏保留 `Ctrl+T` 历史及自动压缩计入失败响应保留输出。

随后的 0.167.2 在 Google Cloud Vertex AI 上默认启用增量工具更新（如需关闭，可在 `config.toml` 的 `[features]` 下设置 `incremental_tools_legacy_gcp = false`）。

[官方原文：Codex CLI 0.167.2](https://github.com/openai/codex/releases/tag/rust-v0.167.2) · [Codex CLI 0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-11-05 / 2026-11-03 / 2026-11-02</p>

### Codex app 与 iOS 更新 <span class="codex-update-version">26.1103 / 26.1029 / 1.2026.300</span>

桌面端 26.1103 加快了 macOS 与 Windows 的首页、已有会话首屏、PDF 预览与代码审查加载速度，并修复 macOS 无语言设置时集成终端非 ASCII 字符显示异常；26.1029 使内置浏览器支持按住按键类交互控件，并修复搜索过早报零结果问题。

iOS 端 1.2026.300 支持在全屏输入框内直接添加、预览和移除附件，并将任务已读状态与受支持主机跨设备同步；follow-up 默认引导运行中任务，同时改进回复批注引用、自定义 provider 参数保持、发送失败附件重试与跨布局草稿保留。

[官方原文：Codex app 26.1103](https://learn.chatgpt.com/docs/changelog#codex-2026-11-05-app) · [Codex app 26.1029](https://learn.chatgpt.com/docs/changelog#codex-2026-11-03-app) · [ChatGPT for iOS 1.2026.300](https://learn.chatgpt.com/docs/changelog#codex-2026-11-02-mobile)（核对日期：2026-12-24）

</article>

<h2 id="october-2026">2026 年 10 月</h2>

[官方原文：October 2026](https://learn.chatgpt.com/docs/changelog#month-2026-10)

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-29</p>

### Codex app <span class="codex-update-version">26.1027</span>

Windows 端指向 `%LOCALAPPDATA%\Microsoft\WindowsApps\chatgpt-desktop.exe` 的快捷方式在应用更新后继续有效；10 月 31 日补丁新增应用退出或崩溃重开时的“Resume / Keep paused”提示，覆盖过去 24 小时内同一 ChatGPT 账号下中断的本地会话。本轮还修复了 Git 分支切换失败时的状态恢复，可保留原有的已暂存与未暂存变更划分。

[官方原文：Codex app 26.1027](https://learn.chatgpt.com/docs/changelog#codex-2026-10-29-app)（核对日期：2026-12-24）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-29</p>

### Codex CLI <span class="codex-update-version">0.166.0</span>

终端交互界面（TUI）支持用键盘选择对话记录，按词、行或页移动，并结合搜索和自定义快捷键操作。新增 `codex queue --resume`，可在排入消息后恢复尚未加载的 thread；`codex doctor --network-only` 则用于集中检查配置、连接和 WebSocket 问题。

遇到安全拦截时，界面会给出更清楚的原因和可选择的更安全后续提示。本轮还修复了恢复或分叉 thread 时审批与权限设置的保留问题，并改进断线后的恢复。

[官方原文：Codex CLI 0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0)（核对日期：2026-11-02）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-27</p>

### Codex CLI <span class="codex-update-version">0.165.0</span>

新增内置 Google Cloud Vertex AI provider，可通过 `model_provider = "gcp"` 配置；模型目录加入 GPT-6.1 Terra。受支持的模型默认允许在对话中调整 reasoning effort（推理强度）。新建 profile 默认启用 memory v2，并支持将外部 agent 的记忆导入其中。

会话选择器新增仓库过滤，agent command center 支持按目录分组，方便查找关联 worktree 中的会话。app-server API 还加入了实验性的 attached thread fork（附着式 thread 分叉），使用时需留意其实验状态。

[官方原文：Codex CLI 0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0)（核对日期：2026-11-02）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-26</p>

### Work 与 Codex 新增 <span class="codex-update-version">GPT-6.1 Terra</span>

GPT-6.1 Terra 在 ChatGPT Work 和 Codex 中推出，面向 Plus、Pro、Business、Enterprise 和 Edu 计划，适合图像理解、计算机操作和清晰直接的写作。发布时的官方说明明确：它不在 Chat 中提供，不支持 UAE inference residency（阿联酋推理驻留）；Enterprise 的访问还取决于 workspace 可用性和管理员配置。浏览器与计算机操作分别有各自的设置和访问要求。

[官方原文：10 月 26—30 日更新](https://learn.chatgpt.com/docs/whats-new/october-26-30-2026) · [发布日期与说明：ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog#codex-2026-10-26-gpt-61-terra)（核对日期：2026-11-02）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-23</p>

### Codex CLI <span class="codex-update-version">0.164.0</span>

新增十个编号的 `/presets` 槽位，可保存常用提示和斜杠命令；`/model` 与 `/permissions` 支持直接带参数设置模型、推理强度、速度和权限配置。在支持 Kitty 或 Sixel 图形的终端中，全屏对话记录可预览查看过或生成的图片。

企业 MCP 连接支持符合条件的 Codex 账号授权或专用登录；受支持的远程 Bash 命令和 Zsh 快照会话会遮蔽凭据。Amazon Bedrock 设置向导默认开启。本轮也修复了会话恢复、上下文压缩、Windows 代理认证和排队提示等待权限选择等问题。

[官方原文：Codex CLI 0.164.0](https://github.com/openai/codex/releases/tag/rust-v0.164.0)（核对日期：2026-11-02）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-08</p>

### GPT-6.1 Sol Ultrafast 进入 Codex 与 ChatGPT Work

Ultrafast 模式可加快 GPT-6.1 Sol 的 token 生成速度。官方当前将它提供给 Pro $500 以及符合条件的 Enterprise 和 Edu 计划；Enterprise 默认关闭，需由 workspace owner 开启。该模式支持美国和欧洲（EEA 与 Switzerland）的 inference residency。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-10-07 / 2026-10-02</p>

### ChatGPT for iOS <span class="codex-update-version">1.2026.272 / 1.2026.267</span>

iOS 端支持在回复中直接预览 Page，也可打开 Codex task 链接。首屏与锁屏小组件可显示近期任务、剩余用量和重置时间。本轮还重新设计了 approval picker，改进插件入口、长 thread 流式输出、worktree 一致性、离线计算机任务与手动 pairing code 输入。

</article>

<h2 id="september-2026">2026 年 9 月</h2>

[官方原文：September 2026](https://learn.chatgpt.com/docs/changelog#september-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-09-29 / 2026-09-22</p>

### GPT-6.1 Sol、GPT-6 Sol 与 GPT-6 Luna

GPT-6 Sol 与 GPT-6 Luna 开始在 Codex 和 ChatGPT Work 中推出：Sol 适合复杂编码和 agentic workflow，Luna 适合更聚焦、高吞吐的任务。随后上线的 GPT-6.1 Sol 在复杂任务中提供接近 Astra 的能力，但成本更低，适合重复且长时间运行的代码、应用与文档工作。可用性取决于计划、客户端和 workspace settings。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-09-14</p>

### GPT-5.3-Codex-Spark 停止提供，GPT-5.5 公布退役计划

GPT-5.3-Codex-Spark research preview 已从 ChatGPT desktop app、Codex CLI 和 IDE extension 中移除。GPT-5.5 已于 2026-10-14 12:00 PDT（19:00 UTC）起从各计划的 ChatGPT、ChatGPT Work 和使用 ChatGPT 登录的 Codex 中退役；OpenAI API 和使用 API key 认证的 Codex session 不受影响。仍在 workspace defaults、managed configuration、custom agent、scheduled task 或脚本中指定这些模型的用户，需要迁移到账号和客户端当前可选的模型。

[官方原文：退役公告与迁移说明](https://learn.chatgpt.com/docs/changelog) · [现行退役范围与时间](https://learn.chatgpt.com/docs/pricing)（核对日期：2026-11-02）

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-09-05</p>

### Codex MCP server 命令移除

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制文件在 8 月 24 日弃用后正式移除。需要嵌入 Codex 的集成应迁移至 Codex app server；这不影响 Codex 通过 `codex mcp` 连接外部 MCP server。官方仍将 app-server 命令标为实验性功能，不支持生产工作负载。

</article>

<h2 id="august-2026">2026 年 8 月</h2>

[官方原文：August 2026](https://learn.chatgpt.com/docs/changelog#august-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-08-25</p>

### 浏览器扩展、Site tools 与 cloud sign-in

ChatGPT browser extension 除 Chrome 外开始支持 Microsoft Edge、Brave、Opera 和 Vivaldi，可用于 tab mention 和 browser control，但 Opera 不支持 side chat。桌面端内置浏览器也加入 Site tools（WebMCP），让 ChatGPT Work 和 Codex 调用网站提供的工具。部分计划还可在 web、iOS 和 Android 中使用独立的 cloud browser sign-in 流程。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-08-25 / 2026-08-24</p>

### 事件触发的定时任务与 MCP server 弃用

Scheduled tasks 可由 Gmail、Slack 和 GitHub 中受支持的事件触发，例如邮件、指定 Slack channel 消息或 pull request 评论与合并。事件触发的任务不能同时使用基于时间的 schedule。同期 `codex mcp-server` 被标记为弃用，官方建议迁移至 Codex app server；该命令后于 9 月 5 日正式移除。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-08-20 / 2026-08-19</p>

### 桌面端、共享 thread 与 GitLab 集成

macOS 端新增 Apple Messages plugin，并开放本地 Codex thread 的只读快照共享；共享前仍应人工检查敏感信息，因为自动脱敏可能无法覆盖所有内容。Codex cloud 同期推出 GitLab beta，可从 issue 或 merge request 中通过 `@codex` 启动任务，并执行一次性或自动 merge request review。

</article>

<h2 id="july-2026">2026 年 7 月</h2>

[官方原文：July 2026](https://learn.chatgpt.com/docs/changelog#july-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-07-31</p>

### GPT-5.4 退役通知与 Record & Replay 区域扩展

GPT-5.4 和 GPT-5.4 mini 定于 2026-08-31 起不再向使用 ChatGPT 登录的 Codex 用户提供；它们仍保留在 OpenAI API 和使用 API key 认证的 Codex session 中。官方当时建议将 GPT-5.4 迁移到 GPT-5.6 Terra，将 GPT-5.4 mini 迁移到 GPT-5.6 Luna。同日 Record & Replay 扩展至 EU、UK 和 Switzerland，但仍要求 Computer Use 可用且已启用。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-07-30 / 2026-07-29</p>

### 浏览器、多仓库 review、图像编辑与 Sign in with ChatGPT

桌面端 26.727 加入浏览历史、多文件夹项目的跨仓库 review，以及对生成图像添加评论并继续编辑的流程。Sign in with ChatGPT 也开始在 Airtable、GitLab、HubSpot、Notion、Supabase 和 Vercel 等插件与合作方网站中测试；连接插件时，用户仍需单独审阅并批准该插件请求的权限。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-07-23 / 2026-07-09</p>

### ChatGPT Voice、多文件夹项目与桌面端整合

ChatGPT Voice 可在桌面端的 Chat、Work 和 Codex 中通过语音启动、检查或引导其他 thread。本地项目可包含多个相关文件夹，但新 chat、Git 操作以及 `AGENTS.md`、skills 和 `config.toml` 自动发现以主文件夹为准。7 月 9 日起，Codex 正式成为 macOS 和 Windows ChatGPT desktop app 的一部分，现有 Codex app 用户可保留项目、设置和工作流。

</article>

<h2 id="june-2026">2026 年 6 月</h2>

[官方原文：June 2026](https://learn.chatgpt.com/docs/changelog#june-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-25</p>

### Codex Remote 一般可用

Codex Remote 进入一般可用阶段。用户可以从 ChatGPT mobile app 启动或继续连接在 Mac / Windows host 上的 Codex 工作，查看进度，并在手机上审批操作。

Remote Control 改为每台 iOS / Android 设备与每台 host 之间的已认证一对一 QR pairing。官方建议连接前更新 ChatGPT mobile app 与 Codex App；2026-06-08 之后使用过的连接会继续保持配对，更早且不活跃的连接需要重新配对。

本次还新增 DigitalOcean plugin，可让 Codex 创建 DigitalOcean Droplet、配置 SSH 访问，并把它连接到 Codex App 作为 remote workspace。远程连接的设置与排障请继续参考官方 [Remote connections](https://developers.openai.com/codex/remote-connections) 页面。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-22</p>

### ChatGPT for iOS <span class="codex-update-version">1.2026.167</span>

iOS 端新增 per-host personality settings，可在不同 host 上选择 Friendly 或 Pragmatic 风格；goal 现在可直接在 composer 中编辑，forked conversation 也会显示返回原 thread 的链接。

本次还改进了 side chat、composer 自动补全、subagent / task / worktree 创建进度、workspace 文件搜索、code review 草稿、steering 与 host setup / recovery。修复项覆盖长 thread 加载、Face ID 解锁、停止响应、折叠区域以及深色模式 host 指示器等体验细节。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-22</p>

### Codex CLI <span class="codex-update-version">0.142.0</span>

CLI 的 `/usage` 可显示并兑换 earned usage-limit reset credits，包含确认、重试和可用状态刷新。`/plugins` 将 remote plugins 分成 OpenAI Curated、Workspace、Shared with me，并可在合适的 turn 中推荐和安装相关插件。新增 configurable rollout token budgets，可跨 agent threads 跟踪预算、提醒剩余额度，并在耗尽时中止 turn。

本次还加入 indexed web-search mode，用 server-approved URLs 限制直接页面访问；app-server clients 可配置 multi-agent delegation；Codex 也能接收 UTC 定时提醒并查询当前时间。修复重点包括 Linux TUI 挂起恢复、exec-server / stdio MCP 断线恢复、跨系统 remote environment 的路径 / shell / `AGENTS.md` / sandbox 行为、插件加载安装，以及 goal-first threads 的持久化和搜索。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-18</p>

### Codex app <span class="codex-update-version">26.616</span>

桌面端新增 Record & Replay，可在 macOS 上把用户演示过的流程转成可复用 skill；初始开放范围不含 EEA、UK 和 Switzerland，并要求用户或管理员启用 Computer Use。Automations 运行历史新增批量操作，可一键将运行记录标为已读，或归档符合条件的运行记录。Thread handoff 也进入桌面端，可把 thread 移交到已连接 host 上匹配的项目继续处理，必要时也可由 Codex 协调移交。

本次更新还加入用于管理 SSH connections 的 deep links，并改进 Browser Use：当草稿浏览器会话转移到服务器时，visible-tab routing 与 annotations 会继续保留。官方同时标注包含其他性能改进和问题修复。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-18</p>

### Codex CLI <span class="codex-update-version">0.141.0</span>

CLI 远程执行链路继续加强。remote executor 改用经过认证的端到端加密 relay，并在跨平台执行时保留 executor 原生的工作目录、shell 与权限路径。executor plugins 可按 thread 激活 stdio MCP，app-server 也补充了子线程列表、外部 agent import 结果关联，以及 rate-limit reset credits 的读取和兑换能力。

本次更新还改进 realtime、TUI 输入请求和插件发现流程，并修复 hook trust、插件能力路由、Windows sandbox 凭据、SQLite 状态恢复、企业代理 TLS 兼容性等问题。大型工具会话也通过缓存和减少重复请求降低延迟与内存占用。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-16</p>

### EEA、UK 与 Switzerland 区域开放

Codex app 在欧洲经济区、英国和瑞士开放更多能力。Computer Use 可用于 macOS 和 Windows，Codex Chrome extension 可处理需要已登录 Chrome 上下文的浏览器任务。Memories 也可在这些地区使用，用于记住偏好、常见工作流、技术栈和仓库约定，但默认关闭，需要用户主动启用。

Chronicle 同步面向这些地区的 ChatGPT Pro macOS 用户提供 opt-in research preview，可基于近期屏幕上下文帮助 Codex 形成 memories。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-15</p>

### ChatGPT for iOS 与 Codex CLI <span class="codex-update-version">1.2026.160 / 0.140.0</span>

iOS 端新增 workspace file browser、启动新 thread 时的目录选择、diff 展开 / 折叠控制、MCP approval 作用范围选择，以及 Codex 消息和 plan 中的 LaTeX rendering。本轮也改进了运行中 thread、side chat、subagent、profile、activity、settings 和 goal workflow 的显示与恢复体验。

CLI 0.140.0 新增 `/usage` token activity 视图，并增强 `/goal` 对超大文本、粘贴内容和图片附件的保留能力。`codex delete`、`/delete` 与 app-server `thread/delete` 支持带确认保护的永久删除；`/import` 可导入 Claude Code 的 setup、project config 与 recent chats。认证侧加入 managed Amazon Bedrock API-key auth，并将 CLI 与 MCP OAuth 凭据放入本地加密存储。

修复方面，CLI 改善了 SQLite state 重建、`/review`、MCP startup、OAuth 凭据提示、remote plugin uninstall 与后台命令处理。本版本也从 TUI 中移除了实验性的 `/realtime` 语音控制及相关音频依赖。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-11</p>

### Codex app <span class="codex-update-version">26.609</span>

桌面端加入 rate-limit reset banking。Plus / Pro 用户可获得 launch 时的一次免费 reset，并可通过 referral invitations 继续获取；符合条件的 Business 成员也可邀请同事，为 workspace 获取共享 credits。Browser use 新增 Developer mode，可通过 Chrome DevTools Protocol 辅助性能、网络、console、runtime error 与页面状态调试。

本次还把 `/init` 带进 app composer，支持自定义 macOS Dock icons，并为 EEA、UK、Switzerland 之外的 Enterprise 用户开放 Computer Use。Windows Computer Use 增加 per-app access controls；command menu 新增 Unread chats 区域。Browser use 通过 CDP 与 DOM snapshot 优化，官方标注最高可提速约 2 倍。

修复与体验打磨覆盖插件管理、用量限制提示、approval feedback、Browser download / Developer mode recovery、scheduled automations、手动项目排序、Mobile QR pairing、remote-control MFA、SSH 连接和非默认缩放下的 overlay 定位等。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-09</p>

### Codex app、iOS 与 CLI 更新 <span class="codex-update-version">26.608 / 1.2026.153 / 0.139.0</span>

桌面端新增从 Claude Code / Claude Cowork 迁移至 Codex 的流程，并重新设计插件页面，提供标签页、市场入口、分类筛选、键盘导航和更明确的安装操作。

本次更新还包括：

- 移动端支持选择分支、创建 worktree、运行环境 setup script、查看 profile 用量图、使用 `/goal`，以及在变更文件中查看 inline review comments。
- CLI 的 code mode 可直接调用独立 web search；MCP 工具 schema、`codex doctor`、插件市场 JSON 输出、`resume --last` / `fork --last`、沙盒审批与代理网络也获得改进。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-08</p>

### Codex CLI <span class="codex-update-version">0.138.0</span>

`/app` 命令可将当前 CLI thread 移交至 Codex Desktop，支持 macOS 和原生 Windows；Windows workspace 也可直接在桌面端打开。插件命令提供更完整的结构化输出；启动流程增强了对 shell、Linux proxy socket 和 OAuth-backed MCP 凭据的处理。TUI 启动减少重复插件发现，大型 MCP / Ollama stream 与较长历史记录的处理速度也有所提升。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-04</p>

### Codex app 与 CLI 更新 <span class="codex-update-version">26.602 / 0.137.0</span>

桌面端 Profile 新增 activity insights 与 share cards，并修复浏览器、review UI、onboarding 以及插件安装后的配置写入问题。CLI 支持 F13-F24 快捷键、菜单粘贴、企业月度 credit limit 展示、cloud-managed config bundles、remote-control RPC、插件列表 JSON、环境级权限审批，以及 managed MITM proxy CA bundle。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-02</p>

### Sites 预览与 iOS 更新

Codex app 推出 Sites 预览。通过 Sites plugin，可创建、保存、部署和检查网站、dashboard、内部工具、Web App 与游戏，并管理托管环境变量和 secrets。iOS 端新增 Face ID / passcode lock、Windows SSH host 连接与 `/side <prompt>`，同时改进 follow-up prompt、首页和变更文件查看体验。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-06-01</p>

### Amazon Bedrock、终端位置与 CLI <span class="codex-update-version">0.136.0</span>

Codex 可将 Amazon Bedrock 配置为模型 provider，使用 AWS 托管的认证、账号控制和计费运行受支持的 OpenAI 模型。桌面端新增默认终端位置设置。CLI 新增 TUI 可点击链接、会话归档、app-server stdio、远程执行 API key 注册、Windows sandbox alpha provisioning，并对命令安全、Python SDK 文档和 OpenAI Docs skill 做出更新。

</article>

<h2 id="may-2026">2026 年 5 月</h2>

[官方原文：May 2026](https://learn.chatgpt.com/docs/changelog#may-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-05-29</p>

### Windows Computer Use 与远程控制 <span class="codex-update-version">26.527</span>

Computer Use 开始支持 Windows。Codex 可在前台观察、点击和输入，以操作 Windows 桌面应用。远程控制也扩展至 Windows 设备，用户可从 ChatGPT iOS / Android 或 Mac 端 Codex 发起并跟进 Windows 设备上的任务。桌面端同时扩展历史 thread 搜索、背景 subagent identicon，以及 Google Docs / Sheets / Slides 的 Chrome context capture。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-05-28 / 2026-05-26</p>

### Codex CLI <span class="codex-update-version">0.135.0 / 0.134.0</span>

CLI 的 `codex doctor` 增加环境、Git、终端、app-server 和 thread 诊断信息；`/status` 可显示 remote transport 的连接细节；安装脚本支持通过 `CODEX_NON_INTERACTIVE=1` 使用非交互模式。0.134.0 新增本地会话历史搜索，支持大小写不敏感的内容匹配和结果预览。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-05-25 / 2026-05-21 / 2026-05-18</p>

### Codex Mobile、Appshots 与 goal mode

iOS 支持通过 Spotlight 和 Shortcuts 直接打开 Codex Mobile，也可从 iOS 通知进入已完成的 Codex 任务。桌面端推出 Appshots：按下两个 Command 键，即可将当前 macOS 窗口的截图和可用文本发送给 Codex。Goal mode 不再作为实验功能提供，并进入 Codex app、IDE extension 和 CLI；CLI 同步加入 goal 存储与进度跟踪。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-05-14</p>

### 从手机端远程使用 Codex

ChatGPT mobile app 可连接运行 Codex app 的 Mac，并从手机上发起、跟进任务。官方同时补充 remote connections 文档，并发布 Hooks general availability、Codex access tokens 与 Enterprise admin setup guidance。此更新是手机端跟进桌面任务工作流的重要基础。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-05-11 / 2026-05-08 / 2026-05-07 / 2026-05-05</p>

### Auto-review、Chrome、access tokens 与桌面端改进

官方新增 Auto-review 专页，并更新 approvals / sandbox 文档，以说明自动审查与沙盒边界之间的关系。Chrome extension 发布后，Codex 可在浏览器标签页后台协作。Enterprise workspace 可创建 Codex access tokens，供脚本、调度器和私有 CI 使用。桌面端还加入 hooks trust review、dictation cleanup 和可配置 dictation dictionary。

</article>

<h2 id="april-2026">2026 年 4 月</h2>

[官方原文：April 2026](https://learn.chatgpt.com/docs/changelog#april-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-04-30 / 2026-04-23</p>

### Goal 工作流、GPT-5.5 与 Bedrock provider

CLI 0.128.0 开始支持持久化 `/goal` 工作流，包含 app-server API、model tools、运行时 continuation 和 TUI 控制。GPT-5.5 进入 Codex，并被官方标注为多数 Codex 任务的推荐模型。同一阶段的 CLI 更新还加入快速 reasoning 控制、Amazon Bedrock provider、remote thread config/store、Unix socket transport，以及更适合分页场景的 resume / fork。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-04-20 / 2026-04-16</p>

### Codex app 扩展为更完整的工作空间

桌面端新增本地分支搜索、composer 粘贴非图片文件、早期 in-app browser、Computer Use for macOS、Chats、side chat、local environments、worktrees、review，以及面向长任务协作的相关能力。此阶段的变化，使 Codex 更接近一个连接本地项目、浏览器、桌面应用与长周期任务的工作空间。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-04-12 至 2026-04-01</p>

### 命令菜单、Windows updater、review 与 workspace settings

桌面端新增命令菜单文件搜索、Windows Store updater、可折叠 inline review comments、inline / detached review 模式，以及 workspace settings。4 月 7 日，官方调整 ChatGPT 登录用户的模型可用性，移除较早的 gpt-5 / gpt-5.1 / gpt-5.2-codex 系列入口，并保留新的可选模型。

</article>

<h2 id="march-2026">2026 年 3 月</h2>

[官方原文：March 2026](https://learn.chatgpt.com/docs/changelog#march-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-03-25</p>

### 插件系统进入 Codex

Codex 开始支持 plugins。插件是可安装的 bundle，可打包 skills、app integrations 与 MCP server configuration，并可在 Codex app、CLI 和 IDE extensions 中使用。用户既可安装 curated plugins，也可通过本地 marketplace 测试自行 scaffold 的插件。插件结构以 `.codex-plugin/plugin.json` 为核心，并可包含 `skills/`、`.app.json`、`.mcp.json` 与 assets。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-03-24 至 2026-03-11</p>

### 桌面端线程、composer、terminal 与 automations

桌面端新增历史 thread 搜索、Floating Composer v2、composer 中的 skills `@` 菜单、从早期消息 fork conversation、后退/前进按钮、主题自定义、Automations 改版，以及读取当前 thread 集成终端输出的能力。这些更新主要改善上下文查找、任务续接和运行中调试体验。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-03-05 / 2026-03-04 / 2026-03-03</p>

### GPT-5.4 与 Windows 桌面端

GPT-5.4 进入 Codex。官方将其定位为面向专业工作的主力 frontier model，并提供原生 computer-use 能力与实验性 1M context。3 月 4 日，Codex app for Windows 发布，使用 PowerShell 和原生 Windows sandbox，使 Windows 用户无需迁移至 WSL、虚拟机或关闭沙盒，即可使用桌面端。

</article>

<h2 id="february-2026">2026 年 2 月</h2>

[官方原文：February 2026](https://learn.chatgpt.com/docs/changelog#february-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-02-28 至 2026-02-17</p>

### 桌面端稳定性与操作细节

桌面端修复 streaming 过程中 conversation / task view 可能停止更新的问题，并加入 PR 状态 badge、composer 中的 MCP shortcut、队列消息拖拽排序、branch picker 搜索、command palette 中的 MCP 与 personality actions、文件引用的系统文件管理器打开入口，以及 thread 双击重命名。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-02-12 至 2026-02-05</p>

### GPT-5.3-Codex 与 Codex-Spark

GPT-5.3-Codex 发布，面向复杂、真实的软件工程任务。随后，GPT-5.3-Codex-Spark 作为更小、更实时的研究预览模型推出，目标是提供更低延迟的编码体验。同期 Codex app 增加对应模型支持。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-02-02</p>

### Codex app for macOS 发布

Codex app for macOS 发布。它是一个桌面界面，用于并行运行 agent threads、跨项目管理任务，并通过 review pane 查看结果。此版本也为后续 App、Mobile、Remote Control、Computer Use 和插件体验奠定基础。

</article>

<h2 id="january-2026">2026 年 1 月</h2>

[官方原文：January 2026](https://learn.chatgpt.com/docs/changelog#january-2026)

<article class="codex-update-entry">

<p class="codex-update-date">2026-01-28</p>

### 本地任务默认启用 web search

Codex CLI 和 IDE Extension 的本地任务默认启用 web search。默认模式使用 OpenAI 维护的 web search cache；在 `--yolo` 或其他 full access sandbox 设置下，默认使用 live results。用户可通过 `web_search` 配置关闭或切换模式。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-01-23</p>

### Team Config

Team Config 用于集中管理团队共享的 Codex 配置，例如 `config.toml` 默认值、说明文档和团队级工作约定。它适合将个人配置整理为团队可复用的标准。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2026-01-22 / 2026-01-14</p>

### Custom prompts 弃用与 GPT-5.2-Codex API

Custom prompts 已弃用。官方建议改用 skills 承载可复用说明和工作流。GPT-5.2-Codex 开放 API 可用性，也可供使用 API 登录 Codex 的用户选择。

</article>

<h2 id="december-2025">2025 年 12 月</h2>

[官方原文：December 2025](https://learn.chatgpt.com/docs/changelog#december-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-12-19</p>

### Agent skills in Codex

Codex 开始支持 agent skills。Skill 是可复用的说明包，也可包含脚本、参考资料和资源文件，用于帮助 Codex 更稳定地完成特定任务。该能力可在 Codex CLI 与 IDE extensions 中使用。

Skill 可通过 `$skill-name` 显式调用，也可由 Codex 根据提示词自动选择。官方同时采用基于文件夹的标准结构：`SKILL.md` 为必需文件，`scripts/`、`references/` 与 `assets/` 为可选内容。Skill 可安装在用户级 `~/.codex/skills`，也可随仓库放入 `.codex/skills` 供项目共享。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-12-18</p>

### Introducing GPT-5.2-Codex

GPT-5.2-Codex 发布。它是面向 Codex 中 agentic coding 场景优化的 GPT-5.2 版本，重点改进长周期工作、上下文压缩、大型代码变更、Windows 环境表现与网络安全能力。

自该版本起，使用 ChatGPT 登录的 CLI 与 IDE Extension 用户默认使用 `gpt-5.2-codex`。用户也可以通过 `codex --model gpt-5.2-codex`、CLI 中的 `/model`，或更新 `config.toml` 中的 `model` 字段来切换模型。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-12-04</p>

### Introducing Codex for Linear

Codex 支持 Linear 集成。用户可以在 Linear issue 中分配或提及 `@Codex`，从而启动 Codex cloud task。Codex 工作期间会将进度更新回 Linear，并在任务完成后提供链接，便于继续 review、打开 PR 或接着处理后续工作。

</article>

<h2 id="november-2025">2025 年 11 月</h2>

[官方原文：November 2025](https://learn.chatgpt.com/docs/changelog#november-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-11-24</p>

### Usage and credits fixes

官方对 Codex usage 与 credits 展示做出小幅修正。所有用量 dashboard 统一显示“limits remaining”，以保持表达一致；此前 CLI 显示的是“limits used”。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-11-18</p>

### Introducing GPT-5.1-Codex-Max

GPT-5.1-Codex-Max 发布。它是新的 frontier agentic coding model，基于基础 reasoning model 的更新，并面向软件工程、数学、研究等 agentic tasks 训练。

使用 ChatGPT 登录的 CLI 与 IDE Extension 用户默认切换至 `gpt-5.1-codex-max`。官方同时新增 Extra High（`xhigh`）reasoning effort，用于对延迟不敏感、需要更长思考时间的任务；日常任务仍建议使用 medium。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-11-13</p>

### Introducing GPT-5.1-Codex and GPT-5.1-Codex-Mini

Codex 引入 `gpt-5.1-codex` 与 `gpt-5.1-codex-mini`。它们是针对长时间运行、agentic coding tasks 以及 Codex 或类似 agent harness 场景优化的 GPT-5.1 模型选项。

当时，CLI 与 IDE Extension 在 macOS 和 Linux 上默认使用 `gpt-5.1-codex`，Windows 上默认使用 `gpt-5.1`。用户也可通过 CLI 参数、`/model` 命令、IDE 下拉菜单或 `config.toml` 切换。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-11-07 / 2025-11-06</p>

### GPT-5-Codex-Mini 与 GPT-5-Codex 小幅更新

Codex CLI 与 IDE Extension 新增 `gpt-5-codex-mini` 模型选项。该模型是 `gpt-5-codex` 的较小版本，成本更低、能力也更轻量，并在 ChatGPT 订阅内提供约 4 倍可用量。用户接近 5 小时用量限制时，CLI 与 IDE Extension 会建议切换至该模型，以延长可用时间。

随后，GPT-5-Codex 也收到一次小幅更新，重点改进通过 `apply_patch` 进行文件编辑的可靠性。

</article>

<h2 id="october-2025">2025 年 10 月</h2>

[官方原文：October 2025](https://learn.chatgpt.com/docs/changelog#october-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-10-30</p>

### Credits on ChatGPT Pro and Plus

ChatGPT Plus 与 Pro 用户可使用 on-demand credits 获取更多 Codex 用量，用于补充计划内包含的使用额度。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-10-22</p>

### Tag @Codex on GitHub Issues and PRs

GitHub PR 与 Issues 支持提及 `@codex`。用户可以在队友的 pull request 中向 Codex 提问、请求补充修改，或让 Codex 继续处理变更；也可以直接从 GitHub Issue 启动任务，不必离开原有工作流。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-10-06</p>

### Codex is now GA

Codex 正式进入一般可用阶段，并同时发布三项能力：Slack 中的 `@Codex`、Codex SDK，以及新的管理员工具。

本次发布包括：

- Slack 集成：可直接在 Slack 中向 Codex 提问或分配任务。
- Codex SDK：可将驱动 Codex CLI 的同一 agent 集成到自有工具和工作流中，并可配合 Codex GitHub Action 接入 CI/CD。
- 管理员控制与 analytics：ChatGPT workspace 管理员可编辑或删除 Codex Cloud environments，通过 managed config files 设置 CLI 与 IDE 的安全默认值，并查看使用情况和 code review feedback。

</article>

<h2 id="september-2025">2025 年 9 月</h2>

[官方原文：September 2025](https://learn.chatgpt.com/docs/changelog#september-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-09-23</p>

### GPT-5-Codex in the API

GPT-5-Codex 在 Responses API 中开放，也可通过 API Key 在 Codex CLI 中使用。官方表示将持续更新该模型 snapshot；价格与 GPT-5 相同，具体价格和 rate limits 以模型页面为准。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-09-15</p>

### Introducing GPT-5-Codex

GPT-5-Codex 发布。它是进一步针对 Codex 中 agentic coding 优化的 GPT-5 版本，可在使用 ChatGPT 登录的 IDE extension 和 CLI 中使用，并驱动 cloud agent 与 GitHub 中的 Code Review。

本次更新还包括：

- Cloud 前端工程任务支持 image outputs，可在 Codex web 中显示 UI 截图，便于不在本地 checkout 分支的情况下迭代设计。
- Codex CLI 新增 `codex resume`，可从上次位置恢复会话。

</article>

<h2 id="august-2025">2025 年 8 月</h2>

[官方原文：August 2025](https://learn.chatgpt.com/docs/changelog#august-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-08-27</p>

### Late August update

Codex 进入 IDE，提供适用于 VS Code、Cursor 与 Windsurf 的交互式界面，用于更快的本地迭代。用户可以在 IDE 中切换模式与 reasoning effort，并通过 ChatGPT 登录 IDE 与 CLI，减少对 API key 的依赖。

本次更新也支持在本地与 cloud 之间移动工作：用户可从 IDE 将任务移交至 Codex web，并将变更应用回本地。Code Reviews 也获得扩展，不只做静态分析，而是结合 PR 意图、代码库上下文、依赖关系，并可运行代码验证行为变化。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-08-21</p>

### Mid August update

Codex web 支持在提示中附加图片，适合前端修改、白板内容跟进等场景。容器缓存能力也上线，可让新任务和 follow-up 的启动速度明显提升，官方给出的中位启动时间从 48 秒降至 5 秒。

同时，未配置手动 setup script 的环境会自动运行常见包管理器的标准安装命令，包括 yarn、pnpm、npm、go mod、gradle、pip、poetry、uv 与 cargo，以减少新环境中的测试失败。

</article>

<h2 id="june-2025">2025 年 6 月</h2>

[官方原文：June 2025](https://learn.chatgpt.com/docs/changelog#june-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-06-13</p>

### Best of N

Codex 可为同一个任务同时生成多个响应，帮助用户快速比较不同方案，并选择更合适的实现路径。官方同时加入快捷键页面，可通过 macOS 上的 `Command-/` 或其他平台上的 `Ctrl+/` 打开。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-06-03</p>

### June update

Codex 支持在任务执行期间访问互联网，用于安装依赖、升级包、运行需要外部资源的测试等场景。互联网访问默认关闭；Plus、Pro 与 Business 用户可按环境启用，并细化控制允许访问的域名和 HTTP 方法。官方当时说明 Enterprise 用户的互联网访问随后开放。

本次更新还支持在 follow-up 任务中更新已有 pull request，并新增语音听写任务。Profile 菜单中也加入了指向 changelog 的链接。

</article>

<h2 id="may-2025">2025 年 5 月</h2>

[官方原文：May 2025](https://learn.chatgpt.com/docs/changelog#may-2025)

<article class="codex-update-entry">

<p class="codex-update-date">2025-05-22</p>

### Reworked environment page

环境页面经过重新设计，使 code execution 的设置更快、更清晰。官方同时加入重试失败任务的按钮。

</article>

<article class="codex-update-entry">

<p class="codex-update-date">2025-05-19</p>

### Codex in the ChatGPT iOS app

Codex 进入 ChatGPT iOS app。用户离开桌面时，也可以从手机端启动任务、查看 diffs，并推送 PR。

</article>

</div>
</div>

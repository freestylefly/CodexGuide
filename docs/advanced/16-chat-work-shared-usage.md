---
description: "Chat 与 Work 合并及共享额度指南，说明 2026 年 12 月 ChatGPT 与 Codex 的入口分工、Instant 与高推理能力边界、共享额度计费规则与省额规划。"
---

::: tip 最后核对
官方资料最后核对日期：2026-12-25。本文参考 [Chat and Work are now in one place](https://learn.chatgpt.com/docs/whats-new/chat-and-work)、[Pricing 官方文档](https://learn.chatgpt.com/docs/pricing)、[Models 官方文档](https://learn.chatgpt.com/docs/models) 与 [ChatGPT Desktop App 官方文档](https://learn.chatgpt.com/docs/app) 整理。推送进度、套餐额度与费率可能随官方更新调整，请以 `Settings → Usage` 和官方页面为准。
:::

# Chat 与 Work 合并及共享额度指南

2026 年 12 月 14 日起，OpenAI 对 ChatGPT 与 Codex 的入口和额度体系做了两项和每个用户都息息相关的调整：

1. **Chat 与 Work 合并为一个入口**：过去在 **Work 标签页** 里的建站、做幻灯片、云端文件编辑和内置浏览器操作，现在直接放进了任意 ChatGPT 对话里，不用再来回切换模式；**但 Codex 在桌面端依然保持独立**。
2. **ChatGPT 与 Codex 共享使用额度**：在 **Plus、Pro、Business** 套餐下，你用 ChatGPT 做高推理思考或生成图片，会和 Codex 跑任务共同消耗同一份额度——只有 **Instant 模式的纯文本回复不计入**。

这篇指南帮你快速理清合并后“什么事该去哪做”、额度到底怎么扣、用完会怎样，以及怎么花最少额度办最多事。

---

## 这次变化覆盖哪些用户与端

- **Plus、Pro、Business**：面向 Web、桌面 App 和移动端逐步推出。
- **Enterprise**：从 beta 阶段起步，由工作区管理员决定向哪些角色开放。
- **如果界面里仍看到分开的 Chat 和 Work 选项**：说明你的账号还在灰度过渡期；需要创建文件或执行工作流时继续先选 `Work`，其余体验与本文一致。

---

## 合并后怎么选入口：ChatGPT vs Codex

Chat 和 Work 合并后，很多读者反而更容易困惑：“既然 ChatGPT 对话里也能建站、改文件、开浏览器了，那什么事还要专门切到 Codex？”

按下面这张对照表判断，一秒就能分清：

| 维度 | ChatGPT（已融合原 Work 能力） | Codex（桌面端独立区 / CLI / IDE / Cloud） |
| --- | --- | --- |
| **核心工作对象** | 对话上下文、上传的附件、云端文件、网页与轻量站点 | **你的本地代码仓库 / 文件夹**、Git 分支、Worktree、终端与云端代码环境 |
| **典型任务** | 快速问答（Instant）、联网调研、多文档整合写方案、生成 PPT/表格、云端改文件、内置浏览器查办事务、轻量 Sites | 读写多文件代码库、跑单测与构建命令、查看 Diff 与 Code Review、提 PR、CI 排障、`AGENTS.md` / Hooks 规范化工程交付、长周期 `∞` Persistent mode |
| **工具与隔离边界** | 云端容器 + 内置浏览器，强调开箱即用 | 本地沙盒（`read-only` / `workspace-write`）、审批策略、Git Worktree 隔离、支持终端与 IDE 深度集成 |
| **额度来源** | Plus / Pro / Business 下与 Codex **共享同一份额度**（Instant 纯文本回复不计入） | 同左；也可通过 **API Key** 单独按 API 计费，与订阅共享额度隔离 |

::: tip 一句话选入口
**不碰本地项目仓库、偏问答/调研/办公文档/网页轻事务 → 留在 ChatGPT**；**要直接读写本地目录、跑终端命令、审 Diff、走 Git/PR 或跑长工程任务 → 切到 Codex**。
:::

---

## Instant 与高推理档位：能力什么时候解锁

合并后的 ChatGPT 输入框把“快问快答”和“动手干活”收进了同一个推理滑块里：

- **默认可以从 Instant 起步**：响应最快，且**纯文本回复不占共享额度**。
- **自动升档或提示升档**：遇到复杂需求时，ChatGPT 会自动切换到更高推理，或者主动建议升档、让你确认。
- **手动调节推理档位**：点击输入框中的模型名称并拖动滑块：
  - **Medium 及以上档位**：解锁完整原 Work 工具能力，可以在**云端创建和编辑文件**，并调用**内置浏览器在网页上执行操作**。
  - **随时切回 Instant**：做完重任务后，可以随时拨回 `Instant` 继续轻聊，避免顺手追问白耗额度。
- **锁定单个模型**：默认滑块可能在不同模型间联动切换；如果你想固定使用某个模型（例如一直用 `GPT-6.2 Sol`），点开模型名选中该模型，滑块就会只在该模型支持的档位间调节。

![image.png](https://cdn.canghecode.com/yanyan/20261225161011570.png)

![image.png](https://cdn.canghecode.com/yanyan/20261225161207352.png)


---

## 共享额度怎么算：一张表看懂“算”与“不算”

这是 12 月更新后最容易踩坑的地方——很多人发现明明没怎么开 Codex，额度却快见底了，往往就是因为在 ChatGPT 里频繁触发了高推理或生图。

| 使用行为 | 是否计入共享额度 | 关键细节与提醒 |
| --- | --- | --- |
| ChatGPT **Instant 模式纯文本回复** | ❌ **不计入** | 即使共享额度已用完，仍可继续用 Instant 聊天 |
| ChatGPT **自动或手动升档至更高推理** | ✅ **计入** | **哪怕是从 Instant 开始发问**，只要系统升档思考，这一步就会计入额度 |
| ChatGPT / Codex **生成图片** | ✅ **计入** | 从 Instant 触发的生图同样计入；Codex 内置生图单轮平均消耗约为无生图同轮对话的 **3–5 倍**（Free 套餐不含 Codex 内置生图） |
| **Codex 本地消息与 Codex Cloud 任务** | ✅ **计入** | 本地和 Cloud 共用同一池；Cloud 任务通常比本地消息消耗更多额度 |
| **Persistent mode（`∞`） / Ultra 模式** | ✅ **计入** | 长时间多轮迭代或多 subagent 并行，会消耗显著更多 token |
| **Desktop Voice / Skydive** | ✅ **计入** | 桌面端 Voice 占现有预算（`$0.05/分钟`，credit 计费 `1.25 credits/分钟`，任务模型 token 另计）；Skydive **静默监听时间也计入** |
| **Sign in with ChatGPT** 等联动能力 | ✅ **计入** | 支持使用 ChatGPT 套餐额度的合作应用及 Plus/Pro 上的 ChatGPT for Excel 等 agentic 功能均共享此额度 |
| **GitHub Code Review**（PR 中 `@Codex` 或自动审查） | ⚠️ **单独计算** | 仅 GitHub 上的 PR 审查走 Code Review 额度；本地或 GitHub 之外的 review 仍计入通用共享额度 |
| **API Key 模式**（CLI / SDK / IDE） | ❌ **完全独立** | 按 OpenAI API 价格另行计费，不占用 ChatGPT 订阅额度，但也不支持 Cloud/GitHub Review 等云端托管特性 |

---

## 各套餐额度、模型单价与速度倍率速查

理解“为什么同样发 20 条消息，有人够用一周、有人两小时见底”，关键看三个变量：**套餐层级、模型单价、速度倍率**（以下数据核对日期：2026-12-25，具体以官网和客户端为准）。

### 1. 套餐层级与 5 小时参考容量

- **Free（`$0`）/ Go（`$8/月`）**：桌面端提供 `GPT-6 Luna` Standard 速度（视推送情况）；适合轻度体验。
- **Plus（`$20/月`）与 Standard Business（`$20/人/月` 年付，`$25/人/月` 月付）**：采用 **5 小时滑动窗口 + 周限额** 机制。官方给出的 5 小时本地消息**估算区间**参考如下（非固定条数，上下文越长、工具调用越多，单条占比越大）：
  - `GPT-6.3 Astra`：约 `18–150` 条
  - `GPT-6.2 Sol`：约 `17–180` 条
  - `GPT-6.1 Terra`：约 `35–285` 条
  - `GPT-6 Luna`：约 `350–3,000` 条
- **Pro（`$100 / $200 / $500/月`）**：目前**没有固定 5 小时上限**（仍有整体用量策略，以 Usage 面板为准）；其中更高档位解锁 `Ultrafast` 与 Skydive `Fastest`。
- **Enterprise / Edu**：开通灵活计费（flexible pricing）时无固定速率限制，按 credits 弹性扩展；未开通灵活计费的席位在多数功能上与 Plus 类似（`GPT-6.3 Astra` 限额另算）。

### 2. 模型单价差距（Standard 速度，每 1M tokens）

| 模型 | 输入 | 缓存输入 | 输出 | 相对成本直觉 |
| --- | --- | --- | --- | --- |
| `GPT-6.3 Astra` / `GPT-6.2 Astra` | `200 credits`（`$8`） | `10 credits`（`$0.40`） | `1,000 credits`（`$40`） | 旗舰档（约为 Sol 的 **4 倍**） |
| `GPT-6.2 Sol` / `GPT-6.1 Sol` | `50 credits`（`$2`） | `2.5 credits`（`$0.10`） | `250 credits`（`$10`） | 日常主力档（一次典型 Codex 任务约 2–15 credits） |
| `GPT-6.1 Terra` | `25 credits` | `1.25 credits` | `125 credits` | 写作与视觉轻量档（Sol 的 **1/2**） |
| `GPT-6 Luna` | `2.5 credits` | `0.25 credits` | `12.5 credits` | 极省高频档（Sol 的 **1/20**） |

> 注：表格中 USD 数值摘自官方 Standard 速度按量说明（`GPT-6.3/6.2 Astra` 与 `GPT-6.2 Sol`）；不同协议或购买 credits 的实际单价以你的套餐或企业协议为准。Codex credit 计费**无额外缓存写入费**。

### 3. 速度倍率（相对同模型 Standard 模式）

- **Fast 模式**：`GPT-6.3 Astra`、`GPT-6.2 Sol` 均为 **`2x`**（套餐内含额度与 credits/PAYG 相同；ChatGPT Business 在 `2026-12-31` 前 Fast 暂按 Standard 费率计费）。
- **Ultrafast 模式**：`GPT-6.2 Sol` 在套餐内含额度下为 **`6x`**；通过购买的 credits 或符合条件的 Enterprise PAYG 支付时，在 `2027-02-28` 前按 `3x` 计费，自 `2027-03-01`（太平洋时间）起恢复 `6x`。

---

## 用完共享额度后会发生什么？怎么续接

撞到限额时不用慌，系统不会直接把你“锁在门外”：

1. **Instant 文本聊天照常可用**：哪怕共享额度归零，你依然可以在 ChatGPT 里用 **Instant** 继续纯文本对话。
2. **查看重置倒计时**：
   - 在 ChatGPT 网页 / 桌面端打开 **`Settings → Usage`**，查看剩余额度和下一次重置时间。
   - 在 Codex CLI 会话中输入 **`/status`** 或 **`/usage`**，直接查看当前剩余额度。
3. **三条续接路径**：
   - **等待自动重置**：轻度用户等 5 小时或周窗口刷新即可；
   - **用 ChatGPT Credits 接着跑**：Plus、Pro 和开通灵活计费的团队，达到内含上限后符合条件的请求可自动使用已有 credits，也可按需加购 credits，无需立刻升级整档套餐；
   - **切 API Key 应急**：开发者在本地 CLI / IDE 中可临时切到 API Key 模式，按标准 API 费率继续处理紧急代码任务。

![image.png](https://cdn.canghecode.com/yanyan/20261225161533178.png)


---

## 6 条实用省额习惯（让 Plus 也能稳跑一整周）

1. **日常闲聊和查资料手动留在 Instant**：翻译、润色短句、查概念、问报错含义时保持 `Instant`，如果它建议升档而你其实只需要简答，直接拒绝或改问得更具体。
2. **给任务分层选模型**：日常写代码、改文档用 **`GPT-6.2 Sol`**（价格只有 Astra 的 1/4）；批量整理、格式化、信息抽取用 **`GPT-6 Luna`**；只有跨服务深排查、高难度架构、原生音视频质检或长周期试错再上 **`GPT-6.3 Astra`**。
3. **非紧急别常开 Fast / Ultrafast**：`2x` 到 `6x` 的倍率会让 5 小时窗口消耗成倍放大；日常保持 `Standard` 往往性价比最高。
4. **控制上下文、AGENTS.md 和 MCP 数量**：
   - 只附带和当前任务直接相关的文件或行范围；
   - 大仓库把 `AGENTS.md` 按子目录拆分，不要把几千行规范全塞进根目录；
   - 关闭当前任务不需要的 MCP server（每个已连接 MCP 的工具列表都会占每轮请求上下文）。
5. **用完 Skydive 和 Voice 立刻关监听**：防止后台静默连接偷偷吃掉共享额度。
6. **高消耗任务错峰安排**：准备跑 `Persistent mode（∞）`、大范围重构或批量生图前，先看一眼 `Settings → Usage`，避免在快要开会或急着修线上 Bug 前把窗口额度打空。

---

## 常见问题

### 我怎么知道 ChatGPT 刚才那条回复有没有扣共享额度？

只要你在回复过程中看到“Thinking / 思考”过程、触发了云端文件创建/编辑、调用了内置浏览器或生成了图片，**这一步就计入了共享额度**（即使你发消息前选的是 `Instant`）。想确认实际消耗趋势，定期打开 `Settings → Usage` 对比即可。

### 合并后，以前在 Work 标签页里的历史会话和文件去哪了？

原有工作记录仍保留在你的 ChatGPT 账号中，只是不再需要切单独的 Work 模式才能发起同类任务；而在桌面端，**Codex 依然是独立入口**，你之前的本地项目、Worktree 和线程位置不受影响。

### 团队管理员能看到合并后的用量变化吗？

可以。Business 与 Enterprise 管理员可以在工作区后台查看 ChatGPT 与 Codex 的综合用量趋势与成本分析（详见官方 [ChatGPT usage and cost](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-usage-and-cost) 文档），便于对比合并前后团队的真实消耗。

---

## 下一步

- 想深入理解 token、Prompt Caching 和上下文压缩原理，回看 [理解费用与上下文](./01-cost-context.md)。
- 想把省下来的额度用在刀刃上，回看 [GPT-6.3 Astra 与 Persistent mode 上手指南](./14-gpt-63-astra-guide.md) 和 [Skydive 上手指南](./15-skydive-guide.md)。
- 准备动手把 Codex 接入真实工作流，前往 [实战案例库](../recipes/00-index.md)。

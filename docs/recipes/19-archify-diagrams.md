---
description: "在 Codex 中通过 Archify Skill 生成可验证、可交互的 HTML/SVG 架构图与源码证据图，并对比 Mermaid、Draw.io MCP 与 Archify 的适用边界。"
---

::: tip 最后核对
本文最后核对日期：2026-12-19，基于 [Archify v3.4.0](https://github.com/tt-a1i/archify)（Apache-2.0 协议）官方仓库与文档。Codex Skills 机制请以 [Codex Skills 官方文档](https://learn.chatgpt.com/docs/build-skills) 为准；Archify 的安装命令、预设与 CLI 参数请以 [Archify 官方网站](https://archify.si) 和原仓库 README 为准。
:::

# Codex × Archify：生成可验证、可交互的架构图

第 02 篇介绍了用 [Draw.io MCP](./02-drawio-mcp.md) 让 Codex 绘制可编辑图形。如果你更关心**代码仓库的真实调用关系**、**生成结果能否经过结构与布局校验**，或者希望拿到一份**双击就能在浏览器里搜索节点、追踪上下游并直达源码行号的离线 HTML**，可以尝试另一个开源 Agent Skill——**Archify**。

读完本篇你将能够：

1. 在 Codex 中全局安装 `archify` 与同伴 Skill `archify-pr`。
2. 从一句自然语言需求，或一个本地代码仓库，生成带交互与源码证据（`file:line`）的图表。
3. 使用浏览器离线 Direct Edit（`Shift+E`）微调布局，并按需导出 `.excalidraw` 或通过 CLI 导出可编辑 `.pptx`。
4. 根据实际场景，在 Mermaid、Draw.io MCP 与 Archify 之间做出合适选择。

---

## 1. 核心机制与适用范围

Archify 不让模型直接生成位图或自由拼装裸 SVG，而是让 Agent 先生成 typed JSON IR，再经过 schema、布局、路由与产物检查后，输出**自包含的交互式 HTML/SVG**。

当前版本（v3.4.0）覆盖以下能力：

- **10 种原生交互图型**：`architecture`（架构）、`workflow`（流程）、`sequence`（时序）、`dataflow`（数据流）、`lifecycle`（生命周期）、`erd`、`class`、`tree`、`timeline`、`waterfall`。
- **8 语言本地代码分析**：支持 JS/TS、Python、Java、Kotlin、Go、Rust、C、C++，可在本地零 Token 生成依赖关系、复杂度热点和循环依赖诊断报告。
- **离线直编与多套预设**：浏览器按 `S` 可循环 8 套视觉预设（含 `sketch`、`pastel`、`playbook`、`notebook` 4 套手绘/插画风格）；按 `Shift+E` 可开启离线 Direct Edit。
- **多种离线导出**：支持原生 `.excalidraw`、SVG、PNG、WebP、JPEG、Story 视频（WebM/MP4），以及 **CLI 专用**的可编辑 `.pptx` 演示稿导出。
- **多语言界面**：提供 10 种 Viewer 界面语言（含简繁中文）。
- **协议与演示**：Apache-2.0 开源协议，无需注册账号；在线演示见 [Archify 交互画廊](https://archify.si/gallery)。

---

## 2. 在 Codex 中安装

在终端执行非交互安装命令（`--copy` 会复制 Skill 文件，而非建立软链接）：

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent codex --global --copy --yes
```

> 说明：
> - 如果你只需要单个项目可用，去掉 `--global` 即可。
> - `--agent codex` 也可替换为 `claude-code`、`cursor`、`opencode`、`github-copilot` 或 `devin`。
> - 默认同时安装的 `archify-pr` 只会在 PR diff 存在实质改动时提示是否补充导览图。如果不想让它主动询问，可在 `~/.codex/AGENTS.md` 中添加一行 `[archify pr: on-demand]`；也可以直接移除：
>   ```bash
>   npx -y skills@latest remove archify-pr --agent codex --global --yes
>   ```
> - 安装后的 Skill 带有低频、失败静默的版本更新检查（仅请求 `https://archify.si/skill-updates/archify/stable.json`，不会上传仓库或用户输入，也不会自动下载安装）。如需完全禁用，在环境中设置 `ARCHIFY_UPDATE_CHECK_DISABLED=1`。

---

## 3. 场景 A：无需代码仓库，一句话生成流程图或架构图

打开 Codex CLI 或桌面 App，直接描述系统关系即可：

```text
使用 Archify 画出一条 Web 请求链路：
Browser 调用 API，API 先查 Redis；
缓存未命中时查询 PostgreSQL 并回填 Redis。
```

生成完成后，Codex 会给出本地 `.html` 产物路径和校验结果。你可以直接用浏览器打开它，也可以在对话里继续追问调整：

- `加上鉴权网关，并标注 JWT 校验失败路径`
- `把缓存未命中链路高亮出来`
- `切换到浅色主题`

---

## 4. 场景 B：分析本地代码库，生成带源码行号的架构图

在目标项目根目录启动 Codex，让它基于真实源码出图：

```text
分析当前仓库的核心运行时调用链，使用 Archify 生成一张带源码证据的架构图。
每个核心模块请附上对应文件路径和行号。
```

打开生成的 HTML 后，可以进行以下交互排查：

- **搜索与聚焦**：定位某个模块或组件，点击查看职责与关联的 `file:line` 源码摘录。
- **上下游追踪（Reach）**：选中节点后高亮 `Upstream` 或 `Downstream` 关系，判断改动影响范围。
- **路径高亮（Route）**：选择起点和终点，沿完整拓扑上下文高亮真实通路。
- **本地代码诊断（可选）**：对 JS/TS、Python、Java、Kotlin、Go、Rust、C 或 C++ 仓库，可让 Codex 结合 Archify 代码分析模块输出循环依赖、高耦合模块与复杂度热点报告。

---

## 5. 浏览器离线微调与导出

生成后的 HTML 不依赖外部服务，常用快捷键如下：

| 操作 | 快捷入口 | 说明 |
| --- | --- | --- |
| 进入离线 Direct Edit | 工具栏 `Edit` 或 `Shift+E` | 拖动节点、改文字和样式、磁吸对齐、多选；`sequence`、`timeline`、`waterfall` 会锁定位置 |
| 切换视觉预设 | `S` | 循环 8 套预设，含 `sketch`、`pastel`、`playbook`、`notebook` 4 套手绘/插画预设 |
| 切换明暗主题 | `T` | 在浅色与深色主题间切换 |
| 打开导出菜单 | `E` | 导出 `.excalidraw`、SVG、PNG、WebP、JPEG、Story 视频（WebM/MP4） |

> **关于 Direct Edit 保存**：点击「完成」后修改仅保留在当前浏览器会话中，重新打开原 HTML 会回到初始状态。需要持久化时，请复制或下载 JSON 补丁以便日后重用，原始 JSON 源文件不会被直接改写。

### 导出可编辑 `.pptx`（仅 CLI）

浏览器导出菜单不提供直接导出 `.pptx`。如果图表包含 Story 导览步骤，可在安装了 Skill 的目录或仓库中通过 CLI 离线导出（每个 Story 镜头对应一页幻灯片）：

```bash
node bin/archify.mjs story pptx <story.json|choreography.json> <output.pptx> [--theme light|dark] [--preset name]
```

同时，CLI 也支持离线导出 `.excalidraw`：

```bash
node bin/archify.mjs export-excalidraw <type> <input.json> <output.excalidraw>
```

---

## 6. 进阶：PR 变更图与 CI 防漂移

如果团队希望把架构图纳入日常评审：

- **`archify-pr`**：针对分支或 PR 改动生成本地变更图包；经人工确认后，可将深浅双主题 SVG 附到 GitHub PR，或将单主题视图 SVG 附到 GitLab MR。
- **`archify-action`**：GitHub Action 可在 CI 中对比架构 JSON 与源码变更，支持 `ts`（JavaScript/TypeScript）、`py`、`java`、`kotlin` 四种内置分析语言，并支持 `fail-on-drift` 与持续更新同一条 PR 评论。

---

## 7. 选型对比：Mermaid vs Draw.io MCP vs Archify

三类工具各有侧重，不需要互相取代：

| 维度 | Mermaid | Draw.io MCP（第 02 篇） | Archify（本篇） |
| --- | --- | --- | --- |
| 主要产物 | 纯文本代码，由渲染器即时绘图 | `.drawio` / 可在 Draw.io 中编辑的图 | 经校验的自包含交互 HTML/SVG（可导出 `.excalidraw` 等） |
| 最适合的场景 | Markdown、README、GitHub PR 评论内的轻量内联图 | 自由排版、业务流程图、需要复用既有 Draw.io 图标库的白板协作 | 复杂代码库架构还原、需要源码 `file:line` 证据、交互追踪上下游、结构校验与多格式演示导出 |
| 布局与校验 | 依赖渲染器自动布局（如 Dagre/ELK），节点增多后易连线拥挤 | AI 生成后可在 Draw.io GUI 里自由拖拽 | typed JSON IR + schema/布局/路由检查；生成后可用 `Shift+E` 离线微调 |
| Git Diff 友好度 | 极高（纯文本） | 中等（XML 较繁琐） | 较高（typed JSON 源文件便于审阅，HTML 产物可按需托管或归档） |
| 学习与接入成本 | 最低，无需安装 | 需配置 Draw.io MCP Server | 一条 `skills` 命令安装，无外部账号依赖 |

**什么时候不要选 Archify：**

- 只需要在 `README.md` 或 Issue 评论里快速贴一张 5 个节点的流程图时，直接用 **Mermaid** 最轻。
- 需要团队多人实时拖动白板、或者公司已有成熟 `.drawio` 资产库时，继续用 **Draw.io MCP** 更合适。
- 自动解析既有 Mermaid 文本、在线托管分享链接和完整 WYSIWYG 绘图套件目前不在 Archify 的产品范围内。

---

## 8. 验证清单与边界提醒

跑完一次流程后，建议按下面 4 条核对：

1. **校验回执**：生成结果是否通过 schema、布局和路由检查，没有未解决的报错。
2. **源码证据**：基于代码库生成的节点，点击后是否能对上真实的 `file:line`，而非模型臆测的模块名。
3. **离线打开**：断开网络直接打开生成的 `.html`，搜索、上下游追踪、`Shift+E` Direct Edit 是否可用。
4. **权限与隐私**：本地代码分析在本地完成；如果启用了 `archify-pr` 或 `archify-action` 回写 PR/MR 评论，请在开启前确认仓库可见性与 Token 最小权限。

---

## 参考来源

- [Archify GitHub 仓库（Apache-2.0）](https://github.com/tt-a1i/archify)
- [Archify 官方网站](https://archify.si)
- [Archify 交互画廊](https://archify.si/gallery)
- [Mermaid / draw.io / D2 / Archify 对比说明](https://archify.si/compare)
- [Codex Skills 官方文档](https://learn.chatgpt.com/docs/build-skills)

---
description: "在 VS Code 中使用 Codex 的教程，介绍插件入口、文件上下文、局部修改、解释代码和编辑器内协作方式。"
---

::: tip 最后核对
官方资料最后核对日期：2026-12-24。本文以 VS Code 为例演示 Codex IDE 入口，插件安装、登录、界面名称和可用功能请以当前编辑器插件与 [Codex IDE 官方文档](https://learn.chatgpt.com/docs/codex/ide) 为准；CLI 基础能力可参考 [Codex CLI 官方文档](https://learn.chatgpt.com/docs/codex/cli)。
:::

# 在 VS Code 中使用 Codex


本章介绍如何在 VS Code 代码编辑器中安装 Codex 插件，并通过插件完成开发任务。相比桌面 App，在 VS Code 中使用 Codex 可以更直接地看到文件目录结构和修改前后的对比，适合习惯在编辑器里工作的开发者。

::: tip 其他受支持的 IDE
同一套 Codex IDE 扩展同样支持 **VS Code Insiders**、**Cursor** 和 **Windsurf**；如果你使用的是 **Xcode** 或 **JetBrains IDE**，官方也提供对应的原生/独立集成入口（在 Xcode 的 coding assistant 或 JetBrains 的 AI Chat 中选择 Codex）。
:::

## 安装 Codex 插件

打开 VS Code，点击左侧边栏的「扩展」图标，在搜索框中输入 **Codex**，选择第一个结果，点击「安装」即可。

::: tip
这里安装的是 OpenAI 官方发布的 Codex 扩展，可以直接在编辑器中使用 Codex 的对话与代码辅助能力，并与本地 `CODEX_HOME` 共享账号配置和基础规则。
:::

![搜索并安装 Codex 插件](https://cdn.canghecode.com/codexguide/docs/images/vscode-codex-extension-marketplace.png)

## 打开插件对话窗口

安装完成后，在 VS Code 中打开任意一个项目文件，右上角会出现 Codex / ChatGPT 的图标。点击该图标，右侧边栏就会展开 Codex 的对话窗口。如果看不到图标，也可以打开命令面板（Command Palette）并运行 `Codex: Open Codex Sidebar`。

![文件右上角的插件图标](https://cdn.canghecode.com/codexguide/docs/images/vscode-codex-extension-icon.png)

![展开后的对话窗口](https://cdn.canghecode.com/codexguide/docs/images/vscode-codex-chat-panel.png)

## 开始使用

对话窗口打开后，直接输入需求，Codex 就会开始辅助完成开发任务，用法与 Codex 桌面 App 基本一致。你也可以直接在输入框下方切换当前可用模型（例如 `GPT-6.2 Sol`、`GPT-6.3 Astra`）与权限模式。

**使用 `@` 附带上下文：**

在对话框中输入 `@` 后，可以选择具体文件、当前选中的代码片段或近期会话，让 Codex 直接围绕你正在看的代码进行分析或修改，比让它全局搜索更快、更准确。建议在任务目标明确时优先使用 `@` 指定相关文件。

![使用 @ 指定文件](https://cdn.canghecode.com/codexguide/docs/images/vscode-codex-file-reference.png)

**就地审阅改动与委派云端任务：**

- **就地 Diff 审阅**：Codex 修改完代码后，可在侧边栏直接查看改动摘要和变更行，保留需要的改动，并在同一对话中继续追问或撤回（建议任务前后仍创建 Git 检查点）。
- **本地与云端切换**：短平快的局部修改留在本地迭代（`Work locally`）；当任务范围较大、耗时较长时，也可以在插件内切换至 `Cloud` 委派给 [Codex Cloud](./14-cloud.md) 在云端执行，完成后再回到同一编辑器流程里审查结果。

## App 与 VS Code 插件怎么选

| | Codex 桌面 App | VS Code 插件 |
|---|---|---|
| 适合场景 | 多项目并行、Worktrees、计划任务、Computer Use / Skydive | 边写代码边调用，贴近编辑器工作流 |
| 文件结构可见性 | 需要切换界面 | 直接在编辑器里查看，并可引用当前打开文件与选区 |
| 修改前后对比 | 独立 Review 面板查看 | 可直接在源码旁审阅 Diff 并局部保留 |
| 推荐用户 | 需要多任务编排、自动化或跨应用协作 | 日常编码与局部重构开发者 |

根据自己的使用习惯选择即可，两者可以配合使用。

## 下一步

下一步：[Codex Cloud：使用云端模式](./14-cloud.md)。

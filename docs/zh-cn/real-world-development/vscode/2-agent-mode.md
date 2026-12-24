---
title: "练习 2：代理模式"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也需要修改多个文件并执行测试。开发人员的工作流程往往是：找到所有相关文件、进行更改、运行测试、调试、找出遗漏的文件并再次修改，周而复始。

Copilot 代理模式正适合处理这种工作。它能够在 IDE 中更自主地运行，像开发人员一样探索项目结构、执行必要的更新、运行测试等任务，并自动修复发现的问题。

> [!NOTE]
> 代理模式和云代理的名称相似，但适用于不同的体验。代理模式在 IDE 中执行任务，适合快速反馈和交互；云代理则像团队成员一样异步工作，通过议题和拉取请求与你协作。

在本练习中，你将了解如何使用 Copilot 代理模式探索项目、识别相关文件、协调 UI 和数据层的更改，并在合并前审查生成的代码和测试。

## 场景

游戏列表不断增长，因此你希望用户可以按类别和发行商筛选。上一练习已添加发行商辅助函数；现在将使用 Copilot 代理模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

Tailspin Toys 是为开发者主题桌游提供众筹的平台。用户可以浏览游戏列表并查看详情。它是一个 Astro 应用，页面在构建时渲染为静态 HTML；页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有独立的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中，交互功能使用少量范围明确的 Astro `<script>` 和标准 DOM API 实现。

### 启动网站

项目提供 `npm run dev` 任务，用于启动单一 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回上一练习中使用的 Codespace。此时应已位于 `main` 分支。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
3. 创建并切换到筛选工作分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否要打开 `http://localhost:4321`，请选择 **x** 关闭它。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接，会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的私有隧道，网站服务器正在其中运行。

### 浏览网站

- **主页**：显示桌游列表，包括名称、图片和说明。
- **游戏详情页**：选择某个游戏后，会打开详情页，显示名称、说明、发行商和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的对话。不同练习所需的模式和模型可能不同；相关步骤会注明要求。

使用模板创建项目时，系统已自动生成议题。先让 GitHub Copilot 显示这些待办事项。

1. 在 Chat 视图的代理下拉菜单中选择 **Agent**。Agent 可以跨文件自主规划和实现更改、运行终端命令并调用工具。

   ![Chat 视图中突出显示代理选择器的屏幕截图](../../../_images/shared-chat-mode-selector.png)
2. 选择 **Claude Sonnet 4.5** 模型。

> [!CAUTION]
> 本工作坊作者并非在推荐某个模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此将它列入操作步骤，希望建议保持相对一致，以便获得良好的体验。LLM 输出具有概率性，你得到的建议可能与文档中所述不同，这是正常且符合预期。

> [!NOTE]
> 由于 LLM 输出具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问仓库的待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 审查生成的议题列表。Copilot 会根据它判断对用户最有用的程度为待办事项排序。

## 查看指令文件

开始生成代码前，先查看用于提供上下文的指令文件。本练习会使用 [UI 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中说明了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看整体指导，包括项目架构、组件设计、可测试性和无障碍原则，以及指向 Astro、Tailwind CSS 和 Drizzle 指令的链接。

> [!TIP]
> 指令文件可以引用项目中的其他指令文件和文件。路径相对于指令文件本身。这样可以复用内容、拆分复杂说明，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用做三项独立更新：在数据层 (`src/lib/`) 添加或完善筛选逻辑、添加或更新筛选测试，以及更新游戏列表页面并加入筛选 UI。合并之前还需要运行并通过测试。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的代理下拉菜单中选择了 **Agent**，并且仍选中 **Claude Sonnet 4.5**。
4. 使用待办事项中的相关议题提示 Copilot 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. 观察 Copilot 如何探索项目并定位相关文件，包括数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

6. 按 Copilot 的提示选择 **Continue** 以运行测试。过程中可能会有暂停，甚至有测试暂时失败；Copilot 会在生成代码和运行测试之间反复迭代，直至任务完成且未发现错误。

   ![Copilot Chat 窗格中要求确认运行测试的对话框](../../../_images/ex3-agent-mode-run-tests.png)

   ![Copilot 代理模式完整 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)
7. 检查生成的代码，留意潜在问题。

> [!CAUTION]
> 无论代码由 Copilot 还是其他 AI 工具生成，都必须审查。

8. 返回正在运行的网站，在浏览器中体验新功能。确认所有更改和测试都已审查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜，你已使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。你了解到如何跨 UI 和数据层实现功能、探索项目并协调多文件更改，以及在合并前审查生成的更改和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索：实现分页

随着游戏列表不断增长，网站将需要分页功能。可以提示 Copilot 更新网站以实现分页，并考虑：

- 遵循现有最佳实践，包括使用项目现有指令文件。
- 决定分页的实现方式，例如是否允许用户选择每页条目数，还是使用固定值。
- 编写提示时提供足够的指导，让 Copilot 按照你的预期实现功能。
- 通过后续提示和补充上下文迭代 Copilot 的工作。这是使用 Copilot 的正常流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

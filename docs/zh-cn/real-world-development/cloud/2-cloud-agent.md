---
title: "练习 2：GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一个练习：自定义指令][previous-lesson] |
|:--|

技术债务是许多组织都会遇到的问题，可能是尚未解决的安全问题、需要更新的旧代码，也可能是一直没有时间实现的待办功能。GitHub Copilot 云代理可以自主处理代码更新和功能开发等任务。任务完成后，代理会创建草稿拉取请求 (PR)，供开发人员审查。这样可以将繁琐任务交给代理处理，加快开发进度，让开发人员专注于更高层次的工作。

本练习将介绍如何使用 Copilot 云代理：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初创建网站的承包团队没有为代码编写文档。团队希望先为应用中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现功能。他们想在每个游戏的详情页面上展示同类别的其他游戏，方便用户继续浏览。团队目前只需要一个可用于验收测试用户体验的初步实现。此项工作暂时受阻，而还有优先级更高的议题需要处理。

这类任务很容易被一再推迟，因此适合分配给 Copilot 云代理。代理可以在后台异步工作，让开发人员继续处理其他任务，稍后再回来审查结果并确认实现符合预期。

## 了解 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。分配任务的方式有多种，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿 PR 来跟踪进度、设置工作环境并开始处理任务。你可以在会话进行时或完成后查看其工作过程。解决方案准备好供你审查时，Copilot 会在 PR 中通知你。

## 明确指令范围的重要性

GitHub Copilot 并非魔法，使用它并不能省去思考。即使看似简单的操作，深入分析后也可能包含复杂情况，因此要认真考虑如何界定云代理任务的范围。将其视为 AI 结对程序员：分阶段工作、不断学习、试验并调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此仓库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果你已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没有，现在可以快速查看。将工作分配给 Copilot 云代理前，先只读查看仓库中已有的指令文件，稍后便能观察它们的影响。

在 GitHub 网站或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 约定和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件中。

下一节将 `Code lacks documentation` 议题分配给云代理时，注意查看 PR 是否包含 TSDoc 文档注释、TypeScript 约定和文件头注释。这些要求来自上述指令文件。后续练习审查 PR 时还会再次检查这些内容。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行设置脚本，确保开发环境处于可用状态。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样完成工作。

云代理在 GitHub Actions 中运行。你可以通过 `.github/workflows/copilot-setup-steps.yml` 中的专用设置工作流自定义环境，让代理开始工作前安装所需的开发工具和依赖项。此工作坊已预先配置该工作流，以确保练习顺利进行。它会为单体 Astro 应用安装 Node.js、项目依赖、端到端测试所需的浏览器，以及完成迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可让你从仓库的“Actions”选项卡测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆仓库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆仓库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流文件类似，但有几个关键点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 PR 前，会先在 GitHub Actions 中运行此作业。
- 工作流使用 `workflow_dispatch` 触发器，因此可以从仓库的 **Actions** 选项卡手动运行。这有助于测试设置流程是否成功，而不必等待 Copilot 调用它。

## 添加文档

大家都知道文档很重要，但许多项目中的文档要么已经过时，要么完全缺失。这类技术债务往往无人处理，会拖慢开发效率、增加代码库维护难度，也让新成员更难加入。Copilot 擅长编写文档，因此这是分配给 Copilot 云代理的理想议题。它会在后台生成所需文档，后续练习中再回来审查结果。

1. 在新浏览器标签页中打开 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 任务分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新创建的 PR，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未显示新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应该会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办事项列表。它需要先创建环境（运行前面介绍的工作流）、分析项目并确定处理问题的最佳方案。

13. 查看待办事项列表和它计划完成的任务。
14. 沿 PR 时间线向下滚动，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面，才能看到状态更新。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码并理解当前状态、暂停思考并决定合适的计划，以及编写代码。

这项工作可能需要几分钟。Copilot 云代理的主要优势之一，就是可以异步执行任务，让开发人员有时间处理其他工作。接下来会再分配一项任务给云代理，同时将注意力转向应用的其他功能。

## 为游戏详情页面添加相关游戏部分

将工作拆分开来，可以让你在处理一组任务时，把另一组任务交给 GitHub Copilot 云代理。为设计团队添加相关游戏部分可能不需要很长时间，但仍然可以把这段时间用于其他工作。现在将此任务分配给云代理。

1. 返回 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，议题的首条评论旁会出现 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此你不需要一直监控，而是在完成后审查即可。接下来将了解并使用自定义代理。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。你可以将议题分配给云代理，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课介绍了：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云代理会继续在后台工作。接下来将了解如何创建和使用自定义代理。[Copilot 云代理也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面模块介绍过的自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一个练习：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

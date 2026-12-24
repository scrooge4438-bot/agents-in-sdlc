---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一个练习：管理代理][previous-lesson] |
|:--|

## 审查工作

在本工作坊中，你与 GitHub Copilot 合作处理了多项任务，改善用户体验并添加新功能：为代码添加文档、实现供设计团队迭代的相关游戏功能，以及实现高对比度和浅色模式等无障碍功能。现在查看这些代码更改；如有需要，向 Copilot 提供反馈，改进其工作，然后再允许团队审查。

### 场景

如前面多次强调，引入生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们仍要审查生成的代码，并遵循常规 DevOps 流程。接下来将审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能创建的更改，然后再启用团队审查。

## 安全性与 GitHub Copilot 云代理

Copilot 云代理会异步且自主地执行任务，因此受到一些安全限制：

- Copilot 对仓库只有读取权限，对自己使用的分支才有写入权限。
- 云代理在 GitHub Actions 中运行，并在独立、临时的环境中工作。
- 任何 GitHub Actions 工作流在运行前都需要人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括对 MCP 服务器的访问。

## 审查生成的文档

先查看 GitHub Copilot 云代理创建的第一个 PR：为代码添加文档。此处使用 GitHub.com 上的标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用云代理的防火墙][agent-firewall]。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests** 查看 PR 列表。
3. 打开标题类似 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成工作。这可能需要几分钟，可以趁此时间休息一下或回顾之前的内容。

4. PR 准备好后，选择 **Files changed** 选项卡并审查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增的 TSDoc 文档注释和其他文档。具体更改会有所不同。检查其中的 TSDoc 注释、TypeScript 约定和文件头注释；这些内容来自练习 2 开始时查看的自定义指令文件。
6. 审查完毕且确认更改符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

9. 工作流会出现在 PR 的检查列表中。检查通过后，单体 Astro 应用的项目检查应该会成功。这可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。你可以像给团队成员留言一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论并启动新会话来处理请求。由于生成结果并非确定性结果，我们无法提供唯一固定的提示文字。可以要求 Copilot：

- 为每个代码文件添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 在 PR 中添加一条评论并提及 **@copilot**，提出文档方面的修改要求。可以使用上面的建议，也可以根据需要提出其他具体要求。
2. 选择 **View Session**，查看 Copilot 如何开始新的会话并执行更新。
3. 选择 **Back to pull request** 返回 PR。

   ![Back to pull request 按钮](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

可以继续迭代，直到满意为止。确认结果后，将 PR 从草稿状态改为可供审查，然后合并到主分支。

![将 PR 转为可供审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡并审查生成的代码。
5. 确认更改符合要求后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

8. 等待 PR 的检查通过。单体 Astro 应用的项目检查成功后，可能需要几分钟。
9. **可选：**在 Codespace 中手动测试相关游戏功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 `copilot/fix-8`），然后运行：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已实现相关游戏功能。你可以像之前一样继续迭代，例如要求 Copilot 调整显示的相关游戏数量，或补充文件头注释和 TSDoc 文档注释。请记住，这项工作是在自定义指令更新前分配的。和之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查通过无障碍自定义代理实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在代理页面提出的浅色模式。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待它完成，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，重点检查：
   - 用于切换模式的 UI 控件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式对应的 CSS 或样式更改。
   - ARIA 属性、键盘导航等无障碍属性。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认更改符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows 按钮](../../../_images/shared-approve-workflows.png)

9. 等待 PR 检查完成。单体 Astro 应用的项目检查通过可能需要几分钟。
10. **可选：**在 Codespace 中手动测试无障碍功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称，然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    启动应用，在浏览器中测试高对比度和浅色模式切换，并确认页面重新加载后仍会保留设置。

留意无障碍自定义代理如何引导 Copilot 遵循无障碍最佳实践。如果发现问题或可以改进的地方，可以像之前一样在评论中提及 **@copilot** 并要求它修改。

## 可选练习：继续委派任务

云代理适合处理你可以交给它、自己转而处理其他工作的待办项。可以在仓库中创建更多议题并分配给 Copilot，练习这种工作方式。例如：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云代理工作坊。在这些练习中，你：

- **检查了仓库自带的自定义指令文件**，以便之后观察它们对云代理输出的影响。
- **将议题分配给 Copilot 云代理**，并查看它如何异步设置环境、制定计划和执行工作。
- **创建并使用无障碍自定义代理**，实现高对比度和浅色模式切换。
- **使用 Copilot agents 页面作为任务中心**，监控并引导无障碍会话。
- **审查并迭代云代理创建的拉取请求**，通过 `@copilot` 请求修改并批准工作流。

## 回顾与后续步骤

云代理工作坊已完成。还可以继续探索其他工作坊，进一步练习本课程中学到的内容：

- [VS Code 工作坊](../../vscode/)：直接在 IDE 中使用 Copilot Chat 代理模式和 MCP 集成。
- [CLI 工作坊](../../cli/)：在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理功能。

也可以在自己的仓库中尝试以下后续任务：

- 将重构或提高测试覆盖率的议题分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一个练习：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

---
title: "练习 4：监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云代理处理了三个不同任务，改善用户体验并添加新功能。云代理虽然可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云代理的任务，其中包括 GitHub.com 上的[代理页面][agents-page]。在这个任务中心，你可以查看所有已创建开放拉取请求 (PR) 的代理任务、查看它们执行的操作，也可以在会话进行中提供指导。

在本练习中，你将：

- 查看代理页面，监控云代理任务。
- 在会话进行时引导代理添加新功能。

## 场景

将高对比度模式分配给代理后，团队意识到也可以顺便添加浅色模式。由于代理已经在更新网站样式并添加切换功能，将此功能一并纳入很合理。现在需要引导代理，确保它同时实现高对比度和浅色模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。你应该能看到已分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作。这些操作可能包括：
   - 从仓库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 留意右侧出现的 PR 面板。你可以在这里查看 PR 和更改的文件，以便继续监控。

## 引导云代理

你已经查看了正在进行的任务。接下来要求 Copilot 在实现高对比度模式的同时，也添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。会话标题可能因 Copilot 的命名和任务状态而异。

   ![代理页面中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示环境设置已完成并开始执行任务。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![代理页面中突出显示了 Steer active session while Copilot is working 对话框的云代理任务](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示，并将新要求纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。收到消息时，它会先完成当前步骤，然后将新增要求纳入工作流程。

这通常需要几分钟。等待期间，可以回顾此前学到的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面：这是监控和引导 GitHub Copilot 云代理任务的中心位置。你可以跟踪所有正在进行和已完成的任务、审查代理正在执行的工作，也可以在会话进行时调整范围或提供额外指导。

本课介绍了：

- 使用任务中心和代理页面监控云代理任务。
- 在会话进行时提出额外功能要求。

Copilot 正在完成无障碍功能。接下来将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一个练习：自定义代理][previous-lesson] | [下一个练习：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

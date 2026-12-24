---
title: "课程 3 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，用 Autopilot 根据议题构建筛选功能，并通过交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先通过一项小功能修改了项目。更大的更改需要更稳健的流程。GitHub Copilot CLI 可以配合组织现有流程工作，确保构建的内容符合需求和实践。本课程将从议题开始，使用代理开发流程实现功能、验证代码和行为，最后将更改合并到项目。

> [!NOTE]
> 后续课程会继续使用同一对话和分支。实际工作中，通常会按不同文件类型创建不同分支或 PR；本工作坊为了聚焦核心概念，会使用简化流程。

在本课程中，你将：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 在 Autopilot 模式中实现功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

后续还会更新仓库指令、自定义现有 `quality-checks` 技能、添加 MCP 验证、创建 QA 代理并打开功能 PR。

## 场景

Tailspin Toys 的目录正在扩大，访问者需要按类别和发行商筛选游戏。待办议题描述了功能，但类别组合等细节需要先达成共识。你将使用 Plan 模式解决这些决策，再使用 Autopilot 实现有范围限制的功能。

## 背景

引入 AI 编码代理并不会改变开发工作的基本流程，反而使这些基本步骤更加重要。大多数开发者的流程大致如下：

1. 从说明待办工作的议题开始。
2. 规划需要构建的内容。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并更改。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述方式类似。

遵循标准流程可以确保 AI 生成的代码满足需求，并像手写代码一样经过审查。

## 对话模式

- **Interactive**：代理与你协作，提出更改并等待输入。
- **Plan**：代理先制定计划，不能编辑项目文件。
- **Autopilot**：代理自主编写代码、运行测试并迭代，直至任务完成。

使用 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式。

## 从议题开始

1. 返回 Codespace 并确认星级评分拉取请求已合并。
2. 如果 Codespace 已停止，请重新启动。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main` 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示并返回 **Session** 选项卡。

提示现在会以 `#7`（或类似编号）开头。`#` 可将 GitHub 议题或拉取请求带入上下文。

## 规划筛选功能

规划可以先确定功能实现方式或任务处理步骤，再交给 Copilot。复杂任务尤其适合先花时间规划。接下来切换到 Plan 模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示框下方的模式指示器显示 **Plan**。
2. 在刚才添加的议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot 会探索项目并确定合适的实现方式。根据偏好回答它可能提出的筛选行为澄清问题。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 浏览并审查计划。
6. 要求 Copilot 修改任何不符合你决定的部分。

## 批准 Autopilot

计划已编写并审查后，就可以开始实现。选择 **Accept plan and build on autopilot (recommended)**，或当前版本中含义相同的选项。

1. 确认提示框下方的模式指示器显示 **Autopilot**。
2. 观察 Copilot 按计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后，实现可能会立即开始，因此务必先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再将检查视为已完成。

## 审查并验证

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选实现和测试。
3. 将结果与议题和计划决策进行比较。
4. 审查完成后按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查结果，并要求 Copilot 解决任何失败项。

## 探索新功能

代码审查完成后，启动应用并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中确定的组合。
4. 确认重置和空结果行为符合议题及你的决定。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你已使用不同对话模式构建并审查功能。本课程中你：

- 从 GitHub 议题启动了 Copilot 对话。
- 在 Plan 模式中明确需求。
- 在 Autopilot 模式中实现功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

接下来通过[自定义指令][next-lesson]深入了解如何生成符合文档规范的代码。

## 资源

- [Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

> [!NOTE]
> 如果代理报告缺少依赖或端口冲突，请先解决环境问题，再认为检查完成。

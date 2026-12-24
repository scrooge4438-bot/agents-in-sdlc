---
title: "课程 8 - 创建并合并功能拉取请求"
description: "集中审查筛选实现、指令、技能更新、QA 配置和测试，然后创建拉取请求并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA) 配置和测试都保存在同一分支上。现在将集中审查这些更改并创建拉取请求。本课程会使用 **Agent Merge** 管理合并流程；星级评分 PR 则是由你手动合并的。

> [!NOTE]
> 通常会把功能、指令更新、技能更新和 QA 代理拆分为几个 PR。为了简化本工作坊，我们把完整的筛选和质量工作流保留在同一个对话和分支中，并通过一个 PR 合并。

在本课程中，你将：

- 了解 Agent Merge 及其如何自动管理 PR 合并流程。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 仅在完成审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 现在希望自动化剩余的 PR 工作，同时让开发人员掌握合并授权权。

## 了解 Agent Merge

**Agent Merge** 会自动处理将 PR 合并到目标分支所需的剩余工作。启用后，Copilot 会尝试解决阻塞 PR 的问题，例如修复失败的持续集成 (CI) 检查、回应审查意见，以及在需要时执行 rebase；仓库允许时，随后会启用 GitHub 自动合并。

此前由你自己选择 **Merge pull request** 完成合并。现在 Agent Merge 可以接手这部分工作。启用前仍要先审查更改并确认它们已准备好合并。

> [!IMPORTANT]
> Agent Merge 不会绕过所需批准、分支保护、合并队列、仓库设置或权限。如果操作受阻，请阅读报告的原因；在仓库允许的情况下，完成审查并手动合并。

## 使用 Agent Merge

所有代码都已完成后，先一起审查，再创建 PR 并让 Agent Merge 管理后续流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开代理对话框。
3. 从列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create` 创建新的 PR。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控 PR 的持续集成过程；所有检查通过后，它会尝试完成合并。
7. 确认 Copilot 报告类似“PR #14 was squash-merged successfully”的消息。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理 PR 流程。在本课程中，你：

- 了解了 Agent Merge 及其如何自动管理 PR 合并流程。
- 检查了完整的功能更改和验证证据。
- 创建了筛选功能 PR。
- 在审查后启用了 Agent Merge，并确认 PR 已合并。

下一步将探索[更多实用的 Copilot CLI 斜杠命令][next-lesson]，管理上下文、模型、共享以及可选的云代理委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

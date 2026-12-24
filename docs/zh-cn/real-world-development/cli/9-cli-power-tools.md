---
title: "课程 9 - GitHub Copilot CLI 的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云代理委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

像其他 CLI 工具一样，GitHub Copilot CLI 提供多种用于交互的斜杠命令。这些命令可显示后台信息、提供高级功能并调整配置。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在继续了解其他实用命令。

在本课程中，你将：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 浏览可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、工作树和委派给云代理的可选命令。

## 场景

核心 CLI 工作流程已经完成。现在了解管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot 云代理][about-cloud-agent]等额外功能。

## 管理上下文

处理较大或较复杂的任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，你也可以使用斜杠命令查看或手动压缩上下文。

1. 返回 Codespace；如果 Copilot CLI 尚未打开，请从仓库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌用量，以及上下文在系统指令、工具、消息和可用空间之间的分配情况。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口接近上限时自动压缩上下文。想自行决定压缩时机时，可以使用 `/compact`。切换到无关任务并需要全新对话时，则使用 `/clear` 或 `/new`。

## 选择模型

不同模型的优势各不相同，开发人员也有自己的偏好。Copilot CLI 可列出可用模型并让你选择。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及其用量信息。
3. 保留当前模型、选择另一个模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队成员共享经验有助于大家提升 AI 工具的使用效果。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可分享链接，或发布为 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 如果要共享此会话，请选择合适的目标，例如 `/share file` 可导出本地 Markdown 文件。
3. 在发送给他人或发布之前，先审查导出内容。会话导出可能包含提示、回复和项目详情。

发布链接或 gist 是可选操作。不要发布团队不打算共享的仓库或对话内容。

## 可选扩展

核心工作坊到此结束。Copilot CLI 还提供适用于较大任务的命令：

- `/fleet` 可以把相互独立的子任务分配给多个子代理并行运行。
- `/worktree` 可以为另一个任务创建隔离的 Git 工作树。
- `/delegate` 可以把任务发送给异步工作的 Copilot 云代理；代理可能会创建拉取请求。

这些命令可能创建额外工作树或远程任务，因此属于可选内容。试用前先创建一个新的、范围明确的任务，并通过常规工作流程审查结果。想进一步了解异步代理工作，可以继续学习[云代理工作坊][cloud-workshop]。

## 总结与后续步骤

使用 Copilot CLI 斜杠命令可以调整配置、共享会话并查看后台状态。本课中你：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 浏览可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、工作树和云代理委派的可选命令。

Copilot CLI 还有更多命令值得探索。接下来[回顾已学内容][next-lesson]并了解后续步骤。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/

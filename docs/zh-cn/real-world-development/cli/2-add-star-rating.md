---
title: "课程 2 - 添加星级评分：快速获得成果"
description: "使用 Copilot CLI 小幅修改游戏卡片，在转发的浏览器中审查，并通过首个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试对话后，现在可以首次修改项目。保持改动小而聚焦：游戏数据中已有星级评分，但主页的游戏卡片尚未显示它。你将请代理显示已有评分、审查更改，并通过首个拉取请求 (PR) 合并。

在本课程中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请代理对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，该评分已在游戏详情页展示。但主页的游戏卡片只显示标题、类别、发行商和说明。作为热身练习，你将让代理在每张卡片上显示现有评分——这是一个非常适合首次会话的小型独立改动。

## 对话的组成

**对话**是你使用 Copilot CLI 执行任务的地方。与 Copilot 应用不同，普通 CLI 对话使用终端当前检出的仓库和 Git 分支，不会创建专用工作树。保存的对话可以让你稍后返回同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

对话中有三类内容：你发送的提示和代理回复、代理探索和编辑文件时执行的工具操作，以及可通过 `/diff` 检查的更改。

## 开始对话并请求更改

1. 返回 Codespace。
2. 使用终端快捷键打开终端：<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 运行以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 输入斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保开始新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 审查差异并验证

所有 AI 生成的更改在合并前都应审查，包括小型更改。直接在 Copilot CLI 中检查：

1. 输入 `/diff` 并检查每个更改的文件。
2. 确认卡片在评分存在时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审查检查结果，并请 Copilot 修复失败项。
5. 审查完成后按 <kbd>Esc</kbd> 退出差异视图。

> [!NOTE]
> Copilot 和其他生成式 AI 工具一样，生成结果具有概率性，因此实际代码可能不同。应审查行为，而不是要求某种固定实现。

不要只阅读代码并假设它可以正常运行。请 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的 UI。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示五分制评分。
4. 返回 Copilot，并要求它停止启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并拉取请求

功能已完成。现在创建拉取请求，将代码合并到项目中。

1. 请默认代理提交已审查的更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，打开 PR。
4. 审查更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request** 并确认合并。
6. 返回 Codespace，输入 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜，你已使用 GitHub Copilot CLI 交付第一个更改。本课程中你：

- 在功能分支上开始了聚焦的 Copilot 对话。
- 指示代理对游戏卡片进行小幅修改。
- 使用 `/diff` 审查更改。
- 在转发的浏览器中运行应用并确认星级评分。
- 创建并合并首个 PR。

接下来从筛选议题开始，使用 [Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

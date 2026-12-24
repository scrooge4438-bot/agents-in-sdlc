---
title: "练习 5：管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一个练习：自定义代理][previous-lesson] |
|:--|

使用 GitHub Copilot 代理模式时，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作在本机实时进行，VS Code 中的 Copilot Chat 会显示每次工具调用和文件编辑。你可以直接在聊天中审查每个差异、接受或拒绝单项更改，并通过后续提示引导对话，无需离开编辑器。

本练习将介绍如何：

- 实时监控无障碍代理的工作。
- 审查并接受建议的文件编辑。
- 在会话进行时引导代理，添加浅色模式切换开关，与高对比度模式并存。

## 场景

[练习 4][previous-lesson]中的无障碍自定义代理正在实现高对比度模式。工作进行中，设计团队又提出一项要求：也为觉得默认主题太暗的用户添加浅色模式切换。与其从头开始新对话，不如引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 代理工作时滚动聊天，查看每次工具调用，包括文件读取、文件编辑和请求运行的终端命令。
3. 代理提出文件编辑时，差异会直接显示在聊天中：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让代理再次尝试。
4. 也可以选择聊天顶部的 **Files changed** 指示器，查看本次会话中代理修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待代理完成高对比度模式，并查看它对所做更改的总结。

## 引导代理添加浅色模式

高对比度模式完成后，在同一对话中继续要求添加浅色模式切换。由于继续使用同一会话，代理会保留此前工作的上下文，包括修改的组件、样式方法和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 代理会检查已有更改，并在此基础上提出浅色模式的修改。
3. 像审查高对比度功能一样，逐项审查新编辑，并使用 **Keep** 或 **Undo**。
4. 如果代理偏离了预期（例如尝试以不喜欢的方式重构切换 UI），可以选择聊天输入框旁的 **Stop** 按钮停止它，再发送澄清提示。

> [!TIP]
> 在进行中的会话中引导代理，比从头开始更快。可以用后续提示要求调整（例如“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（例如“不要再添加第三个开关，将浅色模式整合到现有设置面板”），或扩展范围（例如“同时为两个开关添加键盘快捷键”）。

## 审查工作集

提交更改前，快速检查代理修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看所有已更改文件。你应该能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认其中体现了自定义代理要求的无障碍模式，包括 ARIA 属性、键盘导航、语义 HTML 和通过本地存储保存设置。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结与后续步骤

你已使用 Copilot Chat 代理模式监控并引导进行中的会话：逐项审查文件编辑、接受或拒绝更改，并通过后续提示扩展工作，同时保留上下文。

本课中你：

- 实时监控代理工作。
- 接受或拒绝单项文件编辑。
- 通过后续提示在会话进行时引导代理。

下一课将发布无障碍工作并创建 PR，审查本实验中本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一个练习：自定义代理][previous-lesson] | [下一个练习：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

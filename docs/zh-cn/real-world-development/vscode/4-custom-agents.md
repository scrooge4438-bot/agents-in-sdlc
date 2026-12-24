---
title: "练习 4：自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]是针对开发工作流中特定任务或领域创建的专用 AI 助手。你可以在仓库的 `.github/agents` 文件夹中创建 Markdown 文件，为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，帮助它更有效地完成特定类型的工作。团队可以将专业知识整理为可复用代理，例如确保遵循 [WCAG][wcag] 的无障碍代理、遵循安全编码实践的安全代理，或保持测试模式一致的测试代理。

自定义代理由项目 `.github/agents` 文件夹或全局 `~/.copilot/agents` 文件夹中的 Markdown 文件定义。每个文件都包含 YAML frontmatter，至少指定 `name` 和 `description`，后面再用 Markdown 提示描述代理的行为、专业知识和指令。

### 自定义代理与代理技能

自定义代理和[代理技能][agent-skills-concept]有一些相似之处。两者主要通过 Markdown 文件定义，都会告诉 AI 如何执行任务。可以这样区分：**自定义代理是执行工作的角色，技能是它使用的工具**。

自定义代理拥有独立的上下文窗口，并负责协调技能（甚至其他代理）来完成工作。在本练习中，无障碍自定义代理会依据无障碍指南审查并更新网站；在此过程中，它可以调用拉取请求工作流技能，或运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一正确的方法。与 AI 的其他用法一样，需要在适用的环境和场景中测试并不断迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期用户反馈指出，当前深色主题中的文字与背景颜色对比度不足，导致部分用户难以阅读。设计团队因此要求添加可切换的高对比度模式。

无障碍功能至关重要，因此团队希望尽快实现。你将使用自定义代理生成此功能。

本练习将介绍如何：

- 审查现有的无障碍自定义代理。
- 在 Copilot Chat 中使用无障碍代理实现高对比度模式。

## 审查无障碍自定义代理

仓库中已经有一个用于无障碍工作的自定义代理。先审查其内容，了解它将如何引导 Copilot。

返回 Codespace，在终端中从 `main` 创建无障碍工作分支，以便将筛选 PR 与本练习分开：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须包含 `name` 和 `description` frontmatter。

3. 浏览后续部分，了解无障碍网站代码生成职责、最佳实践、HTML/CSS/JavaScript 示例，以及常见陷阱。

## 在 Copilot Chat 中使用自定义代理

VS Code 会在 Copilot Chat 视图底部的代理下拉菜单中显示 `.github/agents` 中定义的自定义代理。选择代理后，聊天会话会使用该代理的指令和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的对话。不同练习所需的模式和模型可能不同；相关步骤会注明要求。

1. 如果代理下拉菜单中尚未选择 **Agent**，请先选择它。

   ![Chat 视图中突出显示代理选择器的屏幕截图](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部显示当前代理的下拉菜单；默认代理通常为 **default**。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat 会探索代码库、提出更改并编辑项目文件。每项编辑都会在聊天中显示对应文件路径和差异，供你审查。
6. 随着编辑进行，**Files changed** 指示器会更新，显示代理修改的文件集合。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际修改仓库，可能会更新 Astro 组件、CSS 和相关测试。

下一课将审查并引导这项正在进行的工作。

## 总结与后续步骤

本课介绍了 GitHub Copilot 的[自定义代理][custom-agents]，也就是针对特定任务和领域设计的专用 AI 助手。团队可以使用自定义代理将专业知识和标准整理成可复用的配置，指导 Copilot 更有效地完成工作。

本课中你：

- 了解了如何定义自定义代理。
- 在 Copilot Chat 的代理模式中使用了自定义代理。

下一步将[监控并引导代理工作][next-lesson]，审查实时更改并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [Awesome Copilot 中的自定义代理][awesome-copilot-agents]

---

| [← 上一个练习：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一个练习：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents

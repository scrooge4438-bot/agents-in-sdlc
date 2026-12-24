---
title: "课程 6 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

如前所述，编写代码之外还有许多工作。我们需要处理数据、外部服务，并让 Copilot 使用 CLI 未内置的自动化功能。MCP 服务器可以让 Copilot 使用更多工具和服务。

在本课程中，你将：

- 了解模型上下文协议 (MCP) 及 Copilot CLI 如何使用它。
- 在尚未配置时添加 Playwright MCP 服务器。
- 让代理操作浏览器并探索筛选功能。

## 场景

单元测试和端到端测试很重要，但要验证 UI 更新，还需要实际与 UI 交互。你希望 Copilot 能像用户一样使用正在开发的网站，从而自动检查更改是否按预期运行，并提高信心。

## 什么是模型上下文协议 (MCP)？

[模型上下文协议 (MCP)][mcp-blog-post]为 AI 代理提供了与外部工具和服务通信的方式。通过 MCP，代理可以实时访问外部工具和服务，从而获取最新信息并代表你执行操作。

MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁。每个 MCP 服务器都代表代理可以访问的一组工具和资源。常见的 MCP 服务器包括：

- **[GitHub MCP Server][github-mcp]**：提供管理 GitHub 仓库、议题和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：通过 Playwright 提供浏览器自动化能力。

还有许多其他 MCP 服务器。GitHub 提供了一个 [MCP 注册表][mcp-registry]，帮助发现和贡献生态系统中的服务器。

> [!CAUTION]
> 使用 MCP 服务器时，应像评估项目依赖项一样审查它。检查源代码、验证发布者，并考虑其安全影响。

## 添加 Playwright MCP

如果 Copilot CLI 中尚未配置 Playwright MCP 服务器，请添加它，让 Copilot 可以像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 中已经配置了 Playwright MCP，请跳过这些设置步骤，直接继续下一部分。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

```plaintext
/mcp add
```

3. 将服务器名称设为 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd> 确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中输入以下命令：

```plaintext
npx -y @playwright/mcp@latest --headless --no-sandbox
```

保存后退出 MCP 对话框。

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd> 退出 MCP 对话框。

## 使用 Playwright 验证

之前你已手动确认功能按预期运行。现在使用 Copilot 中的 Playwright MCP 服务器完成相同检查。

1. 使用以下提示，要求 Copilot 通过 Playwright MCP 验证功能：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

> [!NOTE]
> 通常不必明确要求 Copilot 使用 MCP 服务器，因为它往往会自行判断。不过，说明预期使用的工具有助于获得更一致的结果，也能减少一些上下文用量。

2. 查看 Copilot 在浏览器中执行的步骤，确认它检查了功能行为。
3. 阅读报告并确认结果符合预期。

Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

> [!CAUTION]
> 使用 MCP 服务器前，请审查其来源、发布者和安全影响。

## 总结与后续步骤

恭喜，你已通过 Copilot CLI 中的 Playwright MCP 服务器在真实浏览器中检查功能。本课中你：

- 了解了模型上下文协议 (MCP) 及 Copilot CLI 如何使用它。
- 在尚未配置时添加了 Playwright MCP 服务器。
- 要求代理操作浏览器并探索筛选功能。

下一步将[创建 QA 自定义代理][next-lesson]，把技能和浏览器工具组合到专门的工作角色中。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [将 MCP 服务器添加到 Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

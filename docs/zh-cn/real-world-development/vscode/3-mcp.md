---
title: "练习 3：使用 Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

从代理模式完成筛选功能后，在创建拉取请求之前应先确认它能在浏览器中正常工作。你可以连接 **Playwright MCP 服务器**，让 Copilot 操作真实浏览器来测试，而不必自己逐项操作，然后发布分支并创建 PR。

本练习将介绍：

- 什么是模型上下文协议 (MCP)，以及 MCP 服务器如何为 Copilot 扩展工具。
- 如何在工作区添加 Playwright MCP 服务器。
- 如何要求 Copilot 使用浏览器手动测试筛选功能。
- 如何发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议 (MCP)？

当代理模式能够访问编辑器之外的功能时，它会更加强大。Copilot 使用模型上下文协议 (MCP) 与外部工具和服务通信。MCP 是代理连接这些服务的标准方式。

![代理模式的工作原理示意图，显示它如何与上下文、LLM 和工具交互，其中包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议 (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 代理提供了与外部工具和服务通信的方式。代理可以通过 MCP 实时获取信息（使用资源）并代表你执行操作（使用工具）。

MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁，并负责管理双方之间的通信，例如连接现有 API 或 NPM 包等本地工具。每个 MCP 服务器都代表 AI 代理可以访问的一组工具和资源。

常见的 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供管理 GitHub 仓库的 API，让 AI 代理可以创建仓库、更新仓库，以及管理议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化能力，让 AI 代理可以访问网页、填写表单和选择按钮。

还有许多提供不同工具和资源的 MCP 服务器。GitHub 提供了一个 [MCP 注册表](https://github.com/mcp)，帮助发现和贡献生态系统中的服务器。

> [!CAUTION]
> 出于安全考虑，应像对待项目中的其他依赖项一样审查 MCP 服务器。使用前应仔细查看源代码、验证发布者并考虑安全影响。只使用可信的 MCP 服务器，并谨慎授予其访问敏感资源或执行操作的权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件配置此 VS Code 工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 你应该会看到已经配置好的 `github` 服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

项目模板中预先配置了 `github` 项，因此上一练习中 Copilot 可以读取 GitHub 议题待办列表。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需在本地安装；VS Code 会通过 HTTP 连接，并在 Copilot 首次使用其工具时要求你通过 GitHub 身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]会为 Copilot 提供可控的浏览器，正好可以用于测试功能。

1. 在 `.vscode/mcp.json` 中添加 `playwright` 项，与 `github` 并列，使文件内容如下：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程的 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会运行 `npx @playwright/mcp@latest` 来启动它。`--headless` 标志会让 Playwright 在没有可见窗口的情况下运行浏览器，这适用于无法显示桌面的 Codespace。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 运行端到端测试，因此通常已安装 Playwright 所需的浏览器。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器。Copilot 首次需要某个服务器的工具时，VS Code 会启动它，并询问你是否信任该服务器。

1. 在 `.vscode/mcp.json` 中，`playwright` 项上方会出现 **Start** 操作。选择它以立即启动服务器并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请审查配置并选择信任，以便启动服务器。

手动启动是可选的。如果跳过这一步，VS Code 会在下一步 Copilot 首次需要 Playwright 工具时启动服务器，并询问你是否信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可操作的真实浏览器。代理可以打开页面、访问页面、应用筛选条件并读取结果，然后向你总结观察到的情况。无需离开对话即可快速确认功能是否按预期运行。

Playwright MCP 服务器使用页面的[无障碍树][playwright-mcp-server]而不是截图。这意味着代理会读取带标签的结构化元素（例如按钮、链接和列表项），与辅助技术使用的方式相同。因此，快速功能检查也能初步验证无障碍情况。

连接服务器并启动应用后，要求 Copilot 测试刚完成的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器、逐步完成检查并报告发现。对照议题中的验收标准审查报告；如果发现异常，可以继续提问，或要求 Copilot 在创建 PR 前修复代码。

> [!NOTE]
> 测试前，应用必须运行在 `http://localhost:4321`。如果开发服务器已停止，请先重新启动。Copilot 首次使用 Playwright MCP 服务器时，可能需要下载浏览器；如果报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以发布分支并创建拉取请求 (PR)，供团队审查。

1. 在 Codespace 中打开 **Source Control** 面板，审查 Copilot 所做的更改。
2. 选择 **+** 暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示 Copilot 更改的 Source Control 面板](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到仓库。

## 创建拉取请求

可以通过 github.com 或 GitHub 命令行界面 (CLI) 创建拉取请求。也可以让 GitHub Copilot 创建 PR；它可以查找相关议题并将 PR 与议题关联起来。

1. 打开 Copilot Chat 面板并选择 **New Chat**，开始新会话。
2. 在代理下拉菜单中确认选择了 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 要求 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时，可能会提示你进行 GitHub 身份验证；按照提示完成验证。
5. 查看 Copilot 如何搜索议题、找到正确的议题并创建 PR。
6. 选择 Copilot 提供的链接以审查 PR，但**暂时不要合并**。

## 总结与后续步骤

恭喜，你已：

- 了解模型上下文协议 (MCP) 及 MCP 服务器如何扩展 Copilot 工具。
- 在工作区中添加 Playwright MCP 服务器。
- 使用它在浏览器中手动测试筛选功能。
- 发布分支并为筛选工作创建 PR。

你通过 MCP 服务器测试了功能，但 MCP 只是扩展 Copilot 的一种方式。下一步将[创建自定义代理][next-lesson]，简化无障碍审查等聚焦任务。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

---

| [← 上一个练习：代理模式][previous-lesson] | [下一个练习：自定义代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration

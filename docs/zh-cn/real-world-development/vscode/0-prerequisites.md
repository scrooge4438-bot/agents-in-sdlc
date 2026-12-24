---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要做好准备。你将创建 Tailspin Toys 仓库副本、启动 GitHub [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已可使用。

## 设置实验仓库

本工作坊使用 Tailspin Toys 模板仓库的副本，其中包含完成练习所需的文件。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板仓库][tailspin-template]。
2. 选择 **Use this template** 按钮，然后选择 **Create a new repository**。

   ![模板仓库页面上的 Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你参加由 GitHub 或 Microsoft 指导的活动，请遵循导师提供的说明。否则，请在你有权使用 GitHub Copilot 的组织中创建仓库。

   ![用于设置模板仓库的输入表单](../../../_images/ex0-repository-settings.png)

4. 记下新仓库的路径（**组织或用户名/仓库名**），后续练习会用到它。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建仓库时，系统会自动生成 GitHub 议题待办列表。整个工作坊都会使用这些议题，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成本工作坊的练习。

[GitHub Codespaces][codespaces] 是云端开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，支持多种编程语言、扩展和工具。

1. 打开刚创建的仓库。
2. 选择绿色的 **Code** 按钮。

   ![Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 创建新的 Codespace。

   ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 可能需要几分钟才能创建完成，但这仍比手动安装所有服务快得多。等待期间，可以先探索 GitHub Copilot 的其他功能。

> [!NOTE]
> 后续练习会继续使用这个 Codespace。暂时不要关闭浏览器标签页。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都会提供所需工具和依赖。如果想在本地运行，请在 VS Code 中打开克隆的仓库，并在出现提示时选择 **Reopen in Container**。VS Code 将构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

要使用 GitHub Copilot Chat 代理模式，IDE 中必须安装 GitHub Copilot Chat 扩展。如果使用 GitHub Codespace，通常已经安装该扩展。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可以从 [Visual Studio Code Marketplace 安装][copilot-chat-extension]。也可以在 Visual Studio Code 中打开 Extensions 视图，搜索 **GitHub Copilot Chat** 并选择 **Install**。

安装扩展后，可能还需要使用 GitHub 账户进行身份验证。

1. 返回 Codespace。
2. 如果编辑器右侧没有显示 Copilot Chat，请选择 Codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入类似 “Hello world” 的消息并按 <kbd>Enter</kbd>，以启动 Copilot Chat。
4. 如果尚未完成身份验证，系统会提示你登录 GitHub 账户。按照说明完成身份验证。

   ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证完成后，Copilot Chat 窗口应会显示出来。

## 总结

恭喜，你已创建实验仓库并开始创建 Codespace。完成后即可使用它开始编写代码。

## 下一步

开始使用 Copilot。继续学习[练习 1：自定义指令][next-lesson]，让 Copilot 了解项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/

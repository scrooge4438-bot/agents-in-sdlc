---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习前，需要准备好 Tailspin Toys 仓库副本，以及用于审查代理工作的 [Codespace][codespaces]。

## 设置实验仓库

本练习使用 Tailspin Toys 模板仓库的副本，其中包含完成工作坊所需的文件。之后的练习会在这个仓库中进行。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板仓库][tailspin-template]。
2. 选择 **Use this template** 按钮，然后选择 **Create a new repository**。

   ![模板仓库页面上的 Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你参加由 GitHub 或 Microsoft 指导的活动，请遵循导师提供的说明。否则，请在你有权使用 GitHub Copilot 的组织中创建仓库。

   ![用于设置模板仓库的输入表单](../../../_images/ex0-repository-settings.png)

4. 记下新仓库的路径（**组织或用户名/仓库名**），后续练习会用到它。

## 创建 Codespace

接下来，你将使用 Codespace 完成本工作坊的练习。

[GitHub Codespaces][codespaces] 是云端开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，支持多种编程语言、扩展和工具。

1. 打开刚创建的仓库。
2. 选择绿色的 **Code** 按钮。

   ![Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 创建新的 Codespace。

   ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 可能需要几分钟才能创建完成，但这仍比手动安装所有服务快得多。等待期间，可以先探索 GitHub Copilot 的其他功能，稍后我们也会介绍这些内容。

> [!CAUTION]
> 后续练习会继续使用这个 Codespace。暂时不要关闭浏览器标签页。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都会提供顺利完成练习所需的工具和依赖。如果想在本地运行，请在 VS Code 中打开克隆的仓库，并在出现提示时选择 **Reopen in Container**。VS Code 将构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结与后续步骤

恭喜，你已创建实验仓库并开始创建 Codespace。接下来会使用这个环境完成练习，并了解如何为云代理添加自定义指令。

## 下一步

为云代理添加自定义指令。继续学习[练习 1：自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/

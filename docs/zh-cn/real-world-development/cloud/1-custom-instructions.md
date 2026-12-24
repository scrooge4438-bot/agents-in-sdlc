---
title: "练习 1：自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

上下文是使用生成式 AI 的关键。如果任务需要按照特定方式完成，或 Copilot 需要了解背景信息，就要确保它能访问这些上下文。[指令文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解要做什么，还了解应该如何完成。

在本练习中，你将：

- 了解如何通过仓库自定义指令和路径范围指令，让 Copilot 获取项目背景、编码准则和文档标准。
- 向 `.github/copilot-instructions.md` 添加一项新的仓库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作坊不同，本练习不会比较提示的前后效果。Copilot 云代理会异步处理 GitHub 议题，因此难以实时并排展示差异。你会在本工作坊稍后的练习中，审查云代理创建的拉取请求，并看到指令文件对其工作的影响。

## 指令文件

### 场景

Tailspin Toys 制定了一些开发实践准则和要求，包括：

- 数据层必须包含单元测试。
- UI 应使用深色模式并具有现代感。
- 代码应通过 TSDoc 文档注释提供说明。
- 每个文件开头应有一段注释，说明该文件的用途。

接下来将通过指令文件为 Copilot 提供这些信息，确保它按项目要求完成工作。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以指定编码约定、首选库，甚至说明你希望代码中包含哪些注释，从而引导 Copilot 提供更相关的建议和代码片段。指令既可以适用于整个仓库，也可以针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md` 是一个仓库级文件，会随该仓库的**每个**请求发送给 Copilot。文件应包含适用于大多数请求的项目级信息，例如所用技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md` 文件可针对特定任务或文件类型提供指导，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 的代码生成，不会用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用仓库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整讨论如何创建指令文件超出了本工作坊的范围，但示例项目展示了一种有代表性的组织方式。概括来说：

- 让 `copilot-instructions.md` 专注于项目级指导，例如项目内容、结构和全局编码标准。
- 使用 `*.instructions.md` 文件针对文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供指导。
- 使用自然语言，保持说明清晰，并提供代码应如何编写或不应如何编写的示例。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。通过实践找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应准备一套完善的指令文件。浏览示例项目时，你会发现其中有适用于多种任务的文件，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同产品界面的操作方式有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。本工作坊会在相关课程中介绍对应界面的用法。
>
> 想找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收录了指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花些时间查看仓库自带的指令文件：一个核心文件 `copilot-instructions.md`，以及一组适用于不同任务的 `*.instructions.md` 文件。你可以在编辑器或 GitHub 网站中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 中还包含嵌套的 **GitHub Actions Workflows** 指引。这些内容适用于 Copilot 在此仓库中的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，例如 Astro、Drizzle 数据层和测试指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段；它设置相对于仓库根目录的 glob，用于确定适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会应用这些指令。
5. 查看此项目专门用于创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件底部。留意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可复用的文件，并为 Copilot 提供可参考的示例。这里的路径相对于指令文件，而不是仓库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但目前尚未要求在代码中添加文档注释。接下来将添加 TSDoc 文档注释和文件头注释的规则。

## 添加新的仓库标准

本练习中唯一需要编辑的内容，是添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。后续练习中，云代理会读取此规则。

编辑前，先创建一个分支。云代理会从议题所指向的分支读取指令；此处提交更改，也能让工作过程更清晰。

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加一项编码标准，让代码建议包含文档说明。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到大约位于第 27 行附近的 **Code formatting requirements** 部分。注意其中说明了项目编码标准，但尚无代码文档规则。
3. 在现有标准下方添加以下 Markdown 内容，要求添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所述，指令文件既可以放在仓库级文件 `.github/copilot-instructions.md` 中，为整个项目提供指导；也可以放在 `*.instructions.md` 文件中，针对特定语言、文件类型或任务进行说明。刚才添加的文档注释规则属于项目级标准，因此适合放在仓库级文件中。

## 提交、推送并合并指令更新

云代理会读取议题目标分支中的指令。在下一练习中，你会将议题分配给 Copilot，届时它会从 `main` 创建分支。因此，必须先将指令更新合并到 `main`，云代理才能读取。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 指向 `main` 的拉取请求并将其合并。下一练习中，云代理就会读取这些指令。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并将更改直接提交到 `main`。此处采用分支，是为了模拟真实项目中的工作方式。

## 总结与后续步骤

你已了解 Copilot 如何读取此项目中的指令文件，并向 `.github/copilot-instructions.md` 添加了新的仓库级标准。接下来几课中，你会在云代理创建的拉取请求里看到这项标准的应用。

下一步，将第一个议题[分配给 Copilot 云代理][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

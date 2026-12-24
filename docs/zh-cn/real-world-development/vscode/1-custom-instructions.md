---
title: "练习 1：自定义指令"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

上下文是使用生成式 AI 的关键。如果需要以特定方式完成任务，或 Copilot 需要了解背景信息，就要确保它能访问这些上下文。[指令文件][instruction-files]是提供代码生成指导的主要方式。

本练习将介绍如何：

- 了解如何通过仓库自定义指令和路径范围指令，让 Copilot 获取项目背景、编码准则和文档标准。
- 使用当前指令生成筛选功能的第一个数据切片（发行商辅助函数）。
- 向 `.github/copilot-instructions.md` 添加新的仓库级标准。
- 重新运行相同提示，观察生成代码如何应用新标准。
- 将指令更新和筛选功能切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不符合所有已设定的标准。Copilot 的输出具有概率性。本练习的重点是观察更新指令后行为的**整体变化趋势**，而不是要求每次输出逐字相同。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践准则和要求，包括：

- 数据层必须包含单元测试。
- UI 应使用深色模式并具有现代感。
- 代码应通过 TSDoc 文档注释提供说明。
- 每个文件开头应有一段注释，说明该文件的用途。

接下来将通过指令文件为 Copilot 提供这些信息，确保它按项目要求完成工作。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以指定编码约定、首选库，以及希望代码中包含的注释类型。指令既可以适用于整个仓库，也可以针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md` 是仓库级单一文件，会随该仓库的**每个**请求发送给 Copilot。文件应包含适用于大多数请求的项目级信息，例如所用技术栈、项目概述、最佳实践和全局指导。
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

项目已经包含一个核心 `copilot-instructions.md` 文件，以及一组适用于不同任务的 `*.instructions.md` 文件。先查看它们，再进行更改，以便了解更改的效果。

1. 在 Codespace 中打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 中还包含嵌套的 **GitHub Actions Workflows** 指引。这些内容适用于 Copilot 在此仓库中的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，例如 Astro、Drizzle 数据层和测试指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段；它设置相对于仓库根目录的 glob。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会应用这些指令。
5. 查看此项目专门用于创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件底部。留意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可复用的文件，并为 Copilot 提供示例。这里的路径相对于指令文件，而不是仓库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但目前尚未要求在代码中添加文档。接下来会添加 TSDoc 文档注释和文件头注释的规则。

## 为更改创建分支

先为更改创建分支。

1. 返回上一练习使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的对话。不同练习所需的模式和模型可能不同；相关步骤会注明要求。

为观察自定义指令的影响，先在当前指令文件下发送提示。稍后更新指令，再发送相同提示并比较结果。

1. 关闭之前练习遗留的编辑器选项卡，避免 Copilot 获取不必要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应该放在哪里。
3. 在 Chat 视图的代理下拉菜单中选择 **Agent**，让 Copilot 可以修改文件。

   ![Chat 视图中突出显示代理选择器的屏幕截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件及其测试。
6. 留意建议的辅助函数是带类型的函数：第一个参数为 `db` 客户端，返回带类型的发行商数组。这来自 `.github/instructions/drizzle.instructions.md` 中针对 `src/lib/*.ts` 的数据层约定。
7. 留意建议代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 的输出具有概率性，因此它有可能在没有明确指示的情况下也添加文档注释。如果发生这种情况也没关系；本练习要观察的是更新指令后行为是否变得更加一致。

## 添加新的仓库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加一条仓库编码标准，改进代码建议。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到大约位于第 27 行附近的 **Code formatting requirements** 部分。注意其中记录了项目编码标准，但尚无代码文档规则。
3. 在现有标准下方添加以下 Markdown 内容，要求添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件既可以放在仓库级文件 `.github/copilot-instructions.md` 中，为整个项目提供指导；也可以放在 `*.instructions.md` 文件中，针对特定语言、文件类型或任务进行说明。刚才添加的文档注释规则属于项目级标准，因此适合放在仓库级文件中。

## 重新运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat**，清空上下文。
2. 再次选择 `src/lib/publishers.ts`，让 Copilot 聚焦正确的文件。
3. 发送与之前**完全相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意建议文件现在会以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意建议函数现在会包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用到真实代码中；下一练习会继续使用这项代码。

## 提交指令并推送分支

指令文件与仓库中的其他资源一样，需要通过源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 运行以下命令，确认指令和辅助函数更改都存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他辅助更改（例如测试），也要添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到仓库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并关联到待办列表中关于更新指令文件的议题。Copilot 可以使用项目已连接的 GitHub 工具查找议题、创建 PR 并关闭议题。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上操作。项目模板已将 GitHub 工具连接到工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub；按照提示完成身份验证。稍后的练习会介绍这种连接所使用的模型上下文协议 (MCP)。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认代理选择器中选中 **Agent**。
3. 要求 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR，说明指令更新和新增的发行商辅助函数基础：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建 PR。
5. Copilot 提示允许它代表你执行 GitHub 操作时，先审查命令，再酌情选择 **Allow**。
6. PR 创建后，使用以下提示要求 Copilot 将 PR 合并到 `main`，并更新本地分支：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求执行 GitHub 操作或 shell 命令，请审查命令，再酌情选择 **Allow**。

你现在已在 GitHub Copilot 的帮助下创建并合并拉取请求。

## 总结与后续步骤

你已了解 Copilot 如何读取此项目中的指令文件，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示，观察 Copilot 如何使用**现有**指令。
- 向 `.github/copilot-instructions.md` 添加新的仓库级标准。
- 重新运行相同提示，观察建议的代码如何应用新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习继续使用。

下一步将通过[代理模式][next-lesson]应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

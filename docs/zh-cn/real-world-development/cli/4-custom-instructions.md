---
title: "课程 4 - 使用自定义指令引导 Copilot"
description: "探索仓库指令，添加文档标准，并将它应用到筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文是使用生成式 AI 的关键。如果需要以特定方式完成任务，就应让 Copilot 能够访问相关指导。[指令文件][instruction-files]不仅描述想要什么代码，也说明代码应如何组织。现在筛选功能已经完成，你将探索 Copilot 使用的指令、添加一项文档标准，并将它应用到代码中。

本课程将介绍如何：

- 了解仓库指令和路径范围指令如何传递给代理。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如有可注入的 `db` 参数，也要说明。
- 可复用 Astro 组件应说明其 `Props` 接口；相关代码更改时，应更新注释。
- 保留现有格式和 lint 指南。

接下来使用指令文件为 Copilot 提供这些信息，使它按照项目实践完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以指定编码约定、首选库，以及希望代码中包含的注释类型。指令既可以适用于整个仓库，也可以针对特定文件类型或任务。

指令文件有两种：

- `.github/copilot-instructions.md`：仓库级单一文件，会随该仓库的**每个**请求发送给 Copilot。文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导的文件。

> [!NOTE]
> 其他指令格式及其支持情况会因环境而异。使用特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

项目模板已经包含一组指令文件。先查看这些文件，再进行更改，以便了解更改的效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件中的项目简介和编码指导。此文件适用于该仓库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件，例如 Astro、Drizzle 数据层、测试等指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段；它通过 glob 确定哪些文件适用这些指令。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他指令文件和项目现有文件的引用。这些链接可以将较大的指令拆分为可复用的小文件，并为 Copilot 提供示例。

> [!NOTE]
> `.github/copilot-instructions.md` 中的 **Code formatting guidance** 部分包含项目编码标准，但尚未要求为代码添加文档。接下来会添加 TSDoc 文档注释规则。

## 更新指令文件以符合团队指南

让我们修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约位于第 35 行。
2. 在该部分末尾添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 应用更新后的指引

Copilot CLI 会在对话启动时加载仓库指令。保存指令更新后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在仓库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并检查更改的 TypeScript 文件。留意新增的 TSDoc 注释，并确认它们准确描述代码。

## 总结与后续步骤

你已了解 Copilot 如何读取指令文件，并为筛选功能应用了新的标准。本课程中你：

- 了解仓库指令和路径范围指令如何传递给代理。
- 更新了指令文件，确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来将[自定义并运行可复用的质量检查技能][next-lesson]，确保 lint 和测试以一致方式运行。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

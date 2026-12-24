---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "使用 Copilot CLI 模式、自定义项、MCP 工具和拉取请求自动化，构建、验证并交付 Tailspin Toys 的两项更改。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具，全部通过命令行完成，让你无需切换到图形编辑器也能保持工作流畅。

整个工作坊将围绕 Tailspin Toys 的一个连续工作流展开：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI 并熟悉仓库。
2. 完成一项聚焦的星级评分更改，在浏览器中审查，并手动合并首个拉取请求 (PR)。
3. 从筛选议题开始，在 Plan 模式中确定方案、在 Autopilot 模式中实现，然后在 Interactive 模式中审查。
4. 更新仓库指令，并将其应用于筛选工作。
5. 自定义现有的 `quality-checks` 技能，并使用它运行项目检查。
6. 添加 Playwright 模型上下文协议 (MCP) 服务器，在浏览器中检查筛选行为。
7. 创建 QA 自定义代理，审查要求、覆盖率和验证证据。
8. 审查完整的筛选更改，并对筛选 PR 使用 Agent Merge。
9. 探索用于管理上下文、模型、共享以及可选云代理委派的实用斜杠命令。

本工作坊会创建两个 PR：一个用于星级评分，另一个用于筛选功能及相关的指令更新、技能更新、QA 配置和测试。为了让你逐步体验各项工具，从规划筛选功能到创建其 PR 的工作都会使用同一个对话和分支。

还可以学习[使用 GitHub Copilot CLI 和 Foundry 的可选系列课程][foundry]，通过三个模块准备模型、构建并部署基于目录的托管代理，再将其连接到网站。

## 练习

| 练习 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI |
| [2. 添加星级评分][ex2] | 快速获得成果 | 在游戏卡片中实现星级评分并合并首个拉取请求 |
| [3. 代理模式][ex3] | 规划与实现 | 使用 Plan 和 Autopilot 实现筛选功能 |
| [4. 自定义指令][ex4] | 上下文 | 添加文档标准并应用到筛选代码 |
| [5. 质量检查技能][ex5] | 技能 | 自定义并运行质量检查报告 |
| [6. Playwright MCP][ex6] | 外部工具 | 在浏览器中验证筛选功能 |
| [7. QA 代理][ex7] | 自定义代理 | 组合要求、技能和浏览器验证 |
| [8. 创建拉取请求][ex8] | 拉取请求 | 审查完整更改并使用 Agent Merge |
| [9. 斜杠命令][ex9] | CLI 功能 | 探索上下文、模型、共享和可选委派 |
| [10. 回顾][ex10] | 总结 | 回顾关键概念和后续步骤 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、构建并部署基于目录的 Backer Concierge，并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保已具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 有权限创建仓库和 Codespace
- [ ] 对终端/命令行操作有基本了解

> [!TIP]
> 没有付费计划？已验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所需的代理、MCP、代码审查和 Copilot CLI 功能，因此可以完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已为你启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/

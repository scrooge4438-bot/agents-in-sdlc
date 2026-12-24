---
title: "课程 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审查拉取请求并验证上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公共访问地址。Copilot 可以准备工作流并指导部署，但你仍需负责审查更改并确认网站已上线。

在本课程中，你将：

- 要求 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和拉取请求。
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz 已位于 GitHub 仓库中，但用户仍需要一种简单的方式来体验它。使用 GitHub Pages 发布这个单文件网站，可以通过公共 URL 提供访问，无需添加服务器或运行时依赖。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送以下提示前，请审查批准设置和目标仓库。如果选择**全部批准**，可能不会再收到单独的确认提示。

在 `space-quiz` 的 Copilot 应用会话中发送此提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只在仓库尚未包含 README 时才添加它。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求必要的修正并审查更新后的差异。授权合并前，请等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权代理合并已审查的拉取请求、更改仓库 Pages 设置并发布网站。仅在完成审查并确认仓库和拉取请求后发送。批准设置可能允许这些操作而无需再次确认。

将 `<PR_NUMBER>` 替换为已审查的拉取请求编号，然后发送以下独立提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions 部署工作流，其中包含构建网站、上传产物和部署到 Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 持续跟踪 GitHub Actions 部署运行，直至成功。
2. 打开报告的 URL，并确认 Space Quiz 已加载。

如果代理无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。只有在部署成功且网站已加载后，才能认为任务完成。

## 总结与后续步骤

你的 Space Quiz 现已作为在线网站提供，并且你已验证部署，而不是仅依赖代理的报告。继续学习[课程 13：审查与后续步骤][next-lesson]。

[next-lesson]: ../13-review/

---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。本次工作中，你：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预先创建的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案、在 Autopilot 模式中构建功能，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，定制现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，检查需求、覆盖范围、技能结果和浏览器证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 交付的内容

本工作坊有两个 PR 阶段，每个阶段都基于更新后的 `main` 在独立分支上完成：

1. **星级评分：** 在游戏卡片上显示已有 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流：** 实现筛选功能、更新指令并将其应用到功能、定制 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一对话和分支。为了简化工作坊，这些更改合并到了同一个 PR 中。

## 不同类型的验证

你使用多种方式检查代码：自动化测试、亲自查看浏览器，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按你新设定的格式报告。QA 智能体在 PR 前综合这些结果，并检查需求和测试覆盖范围。

新增测试应解决实际覆盖缺口；QA 运行后无需添加测试也可能是正确结果。合并前请审查代码和证据，并在更改后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了指令、自定义技能、创建 QA 配置文件并设置 MCP 服务器。可在不同对话中复用这些自定义项，并根据团队需求调整。指令定义标准，技能说明可重复执行的任务，自定义智能体定义专业角色，MCP 服务器则连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择**模式和模型**。使用 **Plan** 预先制定方案，使用 **Interactive** 参与范围明确的更改，使用 **Autopilot** 处理定义清晰的任务。例行编辑可选择更快的模型，复杂工作则可选择能力更强的模型。

上下文仍与基础设施同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响结果。

## 继续探索

你已完成核心工作流。还可以探索以下 Copilot CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获取另一种视角。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离其他任务。
- 使用 `/delegate` 将任务交给 Copilot cloud agent。

## 后续步骤

持续使用工具是提升技能的最佳方法！你可以将它用于生产代码、个人项目，或多年一直想做但尚未着手的小应用。与团队分享经验并向他人学习，同时继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

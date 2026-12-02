---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot cloud agent 承担了三项改善用户体验和添加功能的任务。cloud agent 虽然可以异步、自主地工作，但仍需要监控这些任务。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制面板中，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务，查看它执行的操作，还可以在会话进行中提供指导。

本课将学习如何：

- 使用智能体页面监控 cloud agent 任务。
- 在会话进行时请求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。由于当前正在修改网站样式并添加切换功能，因此加入此功能也很合理。现在，你将指导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看目前分配给 Copilot cloud agent 的任务状态：

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的步骤，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他操作。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和采取的方法而有所不同。

4. 同时留意右侧的拉取请求窗格。你可以在此查看 PR 和更改的文件，以便进一步监控任务。

## 指导 cloud agent

现在你已查看正在进行的任务，可以请求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择关于添加高对比度模式的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

    ![智能体控制面板中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时你会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot 智能体页面中的活动会话指导对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求纳入工作流程。

这通常需要几分钟。等待时，可以回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，这是监控和指导 GitHub Copilot cloud agent 任务的中心位置。你可以跟踪所有活动和已完成的任务、审查正在执行的工作，也可以重定向正在运行的任务以调整范围或补充指导。

本课学习了：

- 使用控制面板和智能体页面监控 cloud agent 任务。
- 重定向正在运行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来，我们将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

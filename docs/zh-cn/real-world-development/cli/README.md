---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 是一款交互式终端智能体，可探索代码库、执行任务并将智能体驱动的开发工作直接带到代码所在的位置。它支持计划模式、Autopilot 模式、指令、技能、自定义智能体、Playwright MCP 和拉取请求工作流。

本工作坊采用一套连续的 Tailspin Toys 工作流：

1. 安装 Copilot CLI，并熟悉交互式会话和终端工作区。
2. 完成范围明确的星级评分更改，审查差异并合并第一个拉取请求。
3. 从筛选议题规划功能，并使用智能体模式构建。
4. 更新存储库指令，并将其应用于筛选功能。
5. 自定义并运行 `quality-checks` 技能。
6. 配置 Playwright MCP，并在浏览器中验证筛选行为。
7. 创建 QA 自定义智能体，审查需求、覆盖范围和验证证据。
8. 审查完整的筛选功能更改并创建第二个拉取请求。
9. 使用项目级斜杠命令和其他终端高效工作法。
10. 总结工作流并探索后续资源。

为使工作坊重点明确，你将创建两个拉取请求：先提交星级评分，再提交筛选功能及指令、技能、QA 和测试更新。筛选与质量工作流共用一个分支，以便在探索各项工具时继续基于已有成果构建。

## 课程

| 课程 | 主题 | 说明 |
|--------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 安装 Node.js，并创建自己的 Tailspin Toys 项目副本 |
| [1. 安装 Copilot CLI][ex1] | 设置 | 安装并启动 Copilot CLI |
| [2. 添加星级评分：快速上手][ex2] | 首次更改 | 显示现有评分和空值回退状态，再合并 PR |
| [3. 智能体模式：Plan 和 Autopilot][ex3] | 智能体模式 | 规划并构建筛选功能 |
| [4. 使用自定义指令引导 Copilot][ex4] | 上下文 | 创建并应用存储库指令 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 自定义技能并运行项目检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器验证 | 配置 MCP 并检查筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 需求与覆盖 | 审查需求、测试覆盖和验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查与合并 | 审查完整更改、创建 PR 并使用 Agent Merge |
| [9. CLI 高效工作法][ex9] | 终端工作流 | 使用实用命令、斜杠命令和高效复核方式 |
| [10. 总结与后续步骤][ex10] | 总结 | 回顾工作流和更多资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、部署基于目录的智能体并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保具备：

- [ ] 拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 有权创建存储库和 Codespace
- [ ] 熟悉基本的终端或命令行操作

> [!TIP]
> 没有付费计划？已验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费获取 GitHub Copilot。**Copilot Student** 计划包含本工作坊所需的智能体、MCP、代码审查和 Copilot CLI 功能，可完成所有学习路径。

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始学习

[**从第 0 课“先决条件”开始 →**][ex0]

[callout-student-plan-education]: https://github.com/education/students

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
[ex10]: 10-review/
[foundry]: 8-foundry-agent/

---
title: "第 2 课 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 对游戏卡片进行小改动，在转发的浏览器中审查，并作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在已安装 Copilot CLI，并尝试过一次对话，可以开始对项目做第一次更改。改动将保持很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将让智能体展示评分、审查更改，并将它作为第一个拉取请求合并。

本课将介绍如何：

- 在功能分支上启动专注的 Copilot 会话。
- 请求智能体对项目进行小改动。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发的浏览器中确认更改。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，该评分已显示在游戏详情页上。主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身，你将让智能体在每张卡片上显示现有评分——这项小型、独立的更改非常适合作为第一次会话任务。

## 会话剖析

**会话**是你与 Copilot CLI 协作完成任务的地方。与 Copilot app 不同，普通 CLI 会话使用终端中当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的会话可让你稍后返回同一讨论；文件和分支仍是磁盘上的普通 Git状态。

在会话中会看到三个内容：提示词和智能体的响应、智能体探索与编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 启动会话并请求更改

1. 返回 Codespace。
2. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要的代码。你已使用 Copilot CLI 添加了第一项功能！

## 审查差异

即使改动很小，所有 AI生成的更改在合并前都应接受审查。直接在 Copilot CLI 中探索更改：

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认游戏卡片在评分存在时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审查 Copilot运行的检查结果，并要求修复失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> Copilot 与所有生成式 AI工具一样具有概率性而非确定性，因此你的实际代码可能有所不同。审查行为是否符合预期，而不是期待某一种准确实现。

## 检查更改

不能只阅读代码就假定它能正常运行。让 Copilot 启动网站，以便在 Codespaces转发的浏览器中检查更新后的用户界面 (UI)。

1. 请求 Copilot启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片以五分制显示评分。
4. 返回 Copilot，并让它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

功能已创建，接下来创建拉取请求 (PR)将新代码合并到项目。

1. 请求默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI会推送现有提交并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI显示的 URL，以打开 PR。
4. 审查已更改的文件和检查项。
5. 准备就绪后，选择 **Merge pull request**，再确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI交付第一次更改。具体而言，你：

- 在功能分支上启动了专注的 Copilot会话。
- 指示智能体对游戏卡片进行小改动。
- 使用 `/diff`审查了更改。
- 运行应用，在转发的浏览器中确认了星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选议题开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

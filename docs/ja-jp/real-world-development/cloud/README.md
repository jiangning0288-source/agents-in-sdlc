---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilotクラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilotクラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)**を使用すると、GitHub Copilotがクラウドで非同期に作業できます。GitHubで作業を割り当てると、クラウドエージェントがバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。その間、他の作業を続けられます。

これらの演習では、クラウドエージェントが従うカスタム指示を追加し、GitHub Issueを割り当てて実装を依頼します。カスタムエージェントを確認してアプローチを調整し、エージェントダッシュボードでセッションを監視・操作し、最後にプルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとCodespaceを作成する |
| [1. カスタム指示][ex1] | コンテキスト | クラウドエージェントが従うカスタム指示を追加する |
| [2. クラウドエージェント][ex2] | 非同期エージェント | IssueをCopilotクラウドエージェントに割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し操作する |
| [5.反復改善][ex5] | レビュー | PRをレビューし、Copilotの作業を反復改善して次のステップを選択する |

## 前提条件

このワークショップに参加する前に、次の準備を確認してください。

- [ ] 有効な**Copilot Student、Pro、Pro+、Business、またはEnterprise**プランに加入したGitHubアカウント
- [ ] ご自身のアカウントまたは組織でクラウドエージェントが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、認証済みの学生は[GitHub Education][callout-student-plan-education]でGitHub Copilotを無料で利用できます。**Copilot Student**プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLIの機能が含まれるため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> クラウドエージェントは、**Copilot Student、Pro、Pro+、Business、Enterprise**で利用できます。Copilot Freeを除くすべてのプランが対象です。Copilot BusinessまたはEnterpriseでは、管理者が組織で有効にする必要があります。

> [!NOTE]
> このハーネスではMCPを扱いません。CopilotでMCPサーバーを使用する方法については、[CLIハーネス](../cli/)または[VS Codeハーネス](../vscode/)を参照してください。

## はじめに

**[演習0：前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/

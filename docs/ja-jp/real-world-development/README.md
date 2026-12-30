---
title: "実世界での開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有バックログを使用して、ソフトウェア開発ライフサイクル全体でGitHub Copilotを活用する方法を学びます。反復的な作業で、変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントによる作業管理を行います。

## シナリオ

開発者向けテーマのボードゲームにクラウドファンディングを提供する架空の企業、Tailspin Toysに新しく参加した開発者になったつもりで作業します。チームのバックログはGitHub Issueとして登録済みで、フィルタリングやページネーションなどの機能追加に加えて、アクセシビリティやコーディング標準などの品質改善も含まれています。

## 環境を選択する

GitHub Copilotは、作業場所に関係なく利用できます。構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有のTailspin Toysシナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。PlanモードとAutopilotモード、指示、スキル、カスタムエージェント、Playwright MCP、エージェントマージ、便利なスラッシュコマンドを活用します。

### [GitHub Copilot app][app]

デスクトップアプリで複数のエージェントセッションを並行実行し、セッションモードを切り替え、キャンバスで共同作業し、GitHub Issueとプルリクエストを管理します。

### [GitHub Copilotクラウドエージェント][cloud]

GitHub Issueを非同期エージェントに割り当て、その作業をガイドし、進捗を監視し、作成されたプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio CodeとGitHub CodespacesでGitHub Copilotを使用します。エディターを離れることなく、Copilot Chatのエージェントモード、MCPサーバー、カスタムエージェントを活用できます。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/

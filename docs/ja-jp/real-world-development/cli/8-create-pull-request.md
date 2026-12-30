---
title: "レッスン8 - 機能PRを作成してマージする"
description: "フィルタリング、指示、スキル更新、QAプロファイル、テストをまとめてレビューし、PRを作成してAgent Mergeを使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、指示の更新、スキルの更新、品質保証（QA）プロファイル、テストは1つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト（PR）は手動でマージしましたが、今回は**Agent Merge**にプロセスを管理させます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QAエージェントを複数のPRに分けます。ワークショップを効率化するため、フィルタリングと品質ワークフロー全体を1つの会話とブランチにまとめ、このPRに含めています。

このレッスンでは、次の作業を行います。

- Agent Mergeとは何か、マージライフサイクルをどのように自動化するかを学びます。
- 機能変更全体と検証結果を確認します。
- フィルタリングPRを作成します。
- レビュー後にのみAgent Mergeを有効にし、PRがマージされたことを確認します。

## シナリオ

フィルタリングワークフロー全体を通じて、Copilotを使用して機能の計画、実装、検証を行いました。Tailspin Toysは、マージ承認を開発者の管理下に置いたまま、残りのPR作業を自動化したいと考えています。

## Agent Mergeの概要

**Agent Merge**は、プルリクエストを確定するために必要な残りの作業を自動化します。有効にすると、Copilotは失敗している継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要に応じたrebaseなど、PRの進行を妨げる要因を処理し、リポジトリが許可していればGitHubの自動マージを有効にします。

これまで、**Merge pull request**はご自身で選択していました。Agent Mergeにその作業を任せられます。作業をレビューし、準備ができていると判断してからAgent Mergeを有効にしてください。

## Agent MergeでPRを管理する

コードがすべて作成できたので、まとめてレビューし、PRを作成し、残りのプロセスをAgent Mergeに任せましょう。

1. Codespaceに戻ります。
2. `/agent`を入力してエージェントダイアログを開きます。
3. オプション一覧から**Default**を選択し、<kbd>Enter</kbd>を押します。
4. `/pr create`コマンドで新しいPRを作成します。
5. `/pr agentmerge`を使用してエージェントマージを有効にします。
6. CopilotはPRの継続的インテグレーションプロセスを監視します。すべて成功すると、マージを実行します。
7. Copilotから「PR #14 was squash-merged successfully」のようなメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Mergeは、必要な承認、ブランチ保護、マージキュー、リポジトリ設定、不足している権限を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエスト処理など、開発プロセスの複数の部分を自動化しました。次の作業を行いました。

- Agent Mergeとは何か、マージライフサイクルをどのように自動化するかを学びました。
- 機能変更全体と検証結果を確認しました。
- フィルタリングPRを作成しました。
- レビュー後にのみAgent Mergeを有効にし、PRがマージされたことを確認しました。

次に、コンテキスト、モデル、共有、オプションのクラウド委任に使用できる[Copilot CLIのスラッシュコマンドをさらに確認][next-lesson]します。

## リソース

- [Copilot CLIでプルリクエストを管理する][manage-prs]
- [Copilot CLIコマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

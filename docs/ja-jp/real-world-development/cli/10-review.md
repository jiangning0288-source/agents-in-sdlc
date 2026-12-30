---
title: "レッスン10 - まとめと次のステップ"
description: "Copilot CLIワークフロー、2件のプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

連続したTailspin ToysワークフローでGitHub Copilot CLIを使用しました。次の作業を行いました。

- Codespaceを準備し、Copilot CLIをインストールし、プロジェクトを調査して、フィルタリングIssueを見つけました。
- 星評価を追加し、転送されたブラウザーで結果をレビューして、最初のプルリクエスト（PR）を手動でマージしました。
- フィルタリングIssueから開始し、Planモードでアプローチを定義し、Autopilotモードで構築し、Interactiveモードでレビューしました。
- カスタム指示でエージェントを操作し、既存の`quality-checks`スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証（QA）カスタムエージェントを作成・選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証結果を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリングPRへのAgent Mergeを承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に関するスラッシュコマンドを確認しました。

## 構築した成果

ワークショップには、更新済みの`main`から作成した個別のブランチに対応する2つのPRマイルストーンがあります。

1. **星評価:** ゲームカードに既存の`starRating`と明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks`レポートをカスタマイズし、QAプロファイルを作成し、関連テストを含めます。

フィルタリングの計画からPRの作成まで、同じ会話とブランチを使用しました。ワークショップのコア概念に集中できるよう、作業を1つのPRにまとめました。

## 様々な検証方法

コードは、自動テスト、ブラウザーによる直接確認、MCP経由でのCopilotのブラウザー調査など、複数の方法で確認しました。`quality-checks`スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QAエージェントは、その結果を要件レビューとテストカバレッジの確認と合わせて評価しました。

追加するテストは、本当のギャップを埋める必要があります。新しいテストが不要なQA実行も正しい場合があります。マージを承認する前にコードと検証結果を確認し、変更後は影響を受ける検証結果を更新してください。

## ベストプラクティス

Copilotに提供するコンテキストとツールが作業の方向を決めます。このワークショップでは、指示の更新、スキルのカスタマイズ、QAプロファイルの作成、MCPサーバーの設定を行いました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整してください。指示は基準を設定し、スキルは反復可能なタスクを記述し、カスタムエージェントは専門的な役割を定義し、MCPサーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選択してください。構築前のアプローチ検討には**Plan**、集中した変更への関与には**Interactive**、範囲が明確なタスクには**Autopilot**を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選択してください。

インフラストラクチャと同様にコンテキストも重要です。何を構築するか、なぜ必要か、どのように行うかを明確に説明すると、成果に大きな影響があります。

## その他の機能

コアワークフローはすべて確認しました。さらにCLIで役立つ機能をいくつか紹介します。

- `/review`でコードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck`で問題を一緒に整理し、別の視点を得ます。
- `/fleet`で独立したサブタスクを並列実行します。
- `/worktree`で別のタスクを分離します。
- `/delegate`でタスクをCopilotクラウドエージェントに委任します。

## 次のステップ

どのツールでも改善する最良の方法は、使い続けることです。本番コード、趣味のコード、ずっと構想だけだった小さなアプリに活用してください。学びをチームで共有し、チームの知見から学びましょう。いつものように、ドキュメントも確認してください。

ターミナルからTailspin Toysを拡張する場合は、オプションの[Foundry Backer Conciergeシリーズ][foundry]に進んでください。ほかの環境と比較するには、[VS Codeワークショップ][vscode]、[GitHub Copilot appワークショップ][app]、[Copilotクラウドエージェントワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLIコマンドリファレンス][cli-reference]
- [Copilot CLIのカスタマイズ][customize-cli]
- [Copilot CLIでプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

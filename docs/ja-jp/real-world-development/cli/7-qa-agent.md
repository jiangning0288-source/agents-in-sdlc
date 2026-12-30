---
title: "レッスン7 - QAエージェントを作成して使用する"
description: "Issue要件、quality-checksスキル、Playwright MCPを組み合わせるQAカスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks`スキルを使用して自動チェックを実行し、Playwright MCPでブラウザーからフィルタリング操作を確認しました。ここでは、それらの機能を明確に定義されたQAプロセスを持つカスタムエージェントに統合します。

このレッスンでは、次の作業を行います。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QAエージェントを選択し、フィルタリングIssueに照らして結果をレビューします。

## シナリオ

Tailspin Toysでは、プルリクエスト（PR）を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューします。カスタムエージェントはこのQAプロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdownプロファイルで定義するCopilotの専門化されたバージョンです。プロファイルには、エージェントの目的、指示、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md`にQAの役割を定義し、Copilot CLIで選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチームの基準を記述します。`quality-checks`スキルは反復可能なチェックをパッケージ化します。Playwright MCPはブラウザーツールを提供します。QAプロファイルは、これらの機能を要件評価と結果報告にどのように使用するかをCopilotに指示します。これらを置き換えたり、別の会話を必要としたりしません。

## QAプロファイルを作成する

機能PRを作成する前に、再利用可能なQAプロファイルの作成をCopilotに依頼します。プロファイルには、QAが実行するチェックと守るべき境界を定義します。

1. Codespaceに戻り、フィルタリング会話がInteractiveモードになっていることを確認します。
2. デフォルトエージェントに、新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前にプロファイルを確認し、Copilotが意図したQAワークフローと境界をキャプチャしたことを確認します。これにより、検証だけを行う場合に不完全または過度に広いエージェントが機能を変更することを防げます。

1. `/diff`を入力し、`.github/agents/qa.agent.md`を開きます。
2. frontmatterを読みます。`description`は必須ですが、`name`は任意です。含めるとエージェントに明確な表示名を設定できます。
3. プロファイルの指示を読み、QAが要件から開始し、リポジトリの指示に従い、`quality-checks`スキルを実行し、Playwright MCPを使用することを確認します。
4. QAが根拠となる検証結果を報告し、実装コードの変更前に確認し、コミットやプルリクエスト作成を行わないことを確認します。
5. 生成されたプロファイルでこれらの責務や境界の一部が欠けている場合は、続行前にデフォルトエージェントに修正を依頼します。

## Issueに対してQAを実行する

プロファイル作成後、Copilot CLIは会話開始時にプロジェクトエージェントを読み込みます。同じフィルタリング会話を再開し、QAを選択してIssueと計画上の判断をコンテキストで利用できるようにします。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェントの一覧に表示されない場合があります。エージェントは存在し、上記のコマンドで有効化できます。

2. 次のプロンプトを使用して、QAエージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QAエージェントが作業を開始します。
4. 完了後に提供されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門エージェントをワークフローに追加し、その作業をレビューしました。このレッスンでは、次の作業を行いました。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QAエージェントを選択し、フィルタリングIssueに照らして結果をレビューしました。

実装、スキル更新、QAプロファイル、テスト、検証レポートがレビュー可能な状態になりました。次に、[それらを機能PRにまとめ、Agent Mergeを使用][next-lesson]します。

## リソース

- [Copilot CLI向けカスタムエージェントの作成][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration

---
title: "演習2 - GitHub Copilotクラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：カスタム指示][previous-lesson] |
|:--|

技術的負債に対処していない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、時間不足でバックログに残っている機能リクエストなどがあります。GitHub Copilotクラウドエージェントは、コード更新や機能追加などのタスクを自律的に実行できます。作業完了後は、人間がレビューできるドラフトPRを生成します。これにより定型作業を任せ、開発プロセスを加速し、開発者はより大きな課題に集中できます。

Copilotクラウドエージェントでは次のことを確認します。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- 明確なスコープを持つIssueの重要性
- IssueをCopilotへ割り当てる方法

## シナリオ

Tailspin Toysには解消したい技術的負債があります。最初のサイト作成を依頼した外部開発者はドキュメントを不十分な状態のままにしました。最初のステップとして、アプリケーションのエクスポートされた関数すべてにTSDocドキュメントコメントを追加したいと考えています。

デザインチームはゲーム発見機能の改善を進めています。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを関連ゲームとして表示して、利用者がブラウズを続けられるようにします。最初は洗練された実装ではなく、UXの受け入れテストで使用できる形を求めています。

これらは優先度が下がりやすいタスクの例で、Copilotクラウドエージェントへの割り当てに適しています。エージェントはタスクを非同期で処理するため、開発者はほかの作業を行い、完了後に成果をレビューできます。

## GitHub Copilotクラウドエージェントの概要

[GitHub Copilotクラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formally-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub IssueをCopilotに割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法があります。割り当て後、Copilotは進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップし、タスクに取り組みます。作業中または完了後にセッションを確認でき、レビュー可能になったらプルリクエストで通知します。

## 指示のスコープを明確にする重要性

GitHub Copilotに魔法はありません。考える作業を省略できません。一見単純な操作でも、詳細を確認すると複雑になる場合があります。[クラウドエージェント向けタスクのスコープ][cloud-agent-best-practices]には注意してください。AIペアプログラマーとして扱い、段階的に作業し、学び、実験し、状況に応じて調整します。生成AIを導入してもソフトウェア開発の基本は変わりません。

## リポジトリのカスタム指示

前の演習でカスタム指示とCopilotへの影響を確認しました。カスタム指示演習を完了している場合は`.github/copilot-instructions.md`を確認済みです。まだの場合は、作業をCopilotクラウドエージェントに割り当てる前にリポジトリの指示ファイルを読み専用で確認し、後から影響を識別できるようにします。

リポジトリのGitHub Web UIまたはcodespaceで次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards**セクション、特にTypeScript規約とTSDocドキュメントコメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: 指示を`**/*.test.ts`ファイルにスコープする`applyTo`frontmatterを確認します。

次のセクションで`Code lacks documentation`Issueをクラウドエージェントに割り当てる際、生成されたプルリクエストでTSDocコメント、TypeScript規約、コメントヘッダーを確認します。

## Copilotクラウドエージェントの開発環境をセットアップする

コード作成には、関係者に関係なく特定の環境とセットアップスクリプトが必要になる場合があります。Copilotにタスクを割り当てても同様です。

クラウドエージェントは作業環境に[GitHub Actions][github-actions]を使用します。[セットアップワークフロー][setup-workflow]を`.github/workflows/copilot-setup-steps.yml`で設定し、作業開始前に実行できます。このワークフローにより、必要な開発ツールと依存関係へアクセスできます。ラボでは事前に設定され、Node.js、プロジェクト依存関係、end-to-endテスト用ブラウザーバイナリ、単一Astroアプリ用に移行・シードされたSQLiteデータベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

このファイルは通常のGitHub Actionsワークフローですが、重要な点があります。

- `copilot-setup-steps`という単一ジョブを含み、Copilotがプルリクエストへの作業を始める前に実行します。
- `workflow_dispatch`トリガーにより、リポジトリの**Actions**タブから手動実行できます。Copilotを待たずにセットアップの成功をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古くなっているか、まったくありません。Copilotクラウドエージェントに割り当てるのに適した技術的負債です。

1. 新しいブラウザータブでgithub.comのリポジトリを開きます。
2. **Issues**タブを選択します。
3. **New issue**を選択します。
4. **Blank issue**を選択します。
5. **Title**を`Code lacks documentation`に設定します。
6. **Description**を次に設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create**でIssueを作成します。
8. 右側の**Assign to Copilot**を選択します。

  ![IssueへのCopilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign**を選択します。

  ![Copilot割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests**タブを開き、`[WIP]: Code lacks documentation`のようなタイトルの新しいPRを確認します。
11. 数分後、Copilotがtodoリストを作成します。

> [!NOTE]
> todoリストの表示には数分かかる場合があります。Copilotは環境を作成し、プロジェクトを分析し、最適なアプローチを決定します。

## ゲーム詳細ページに関連ゲームセクションを追加する

GitHub Copilotクラウドエージェントの利点は作業分割です。デザインチーム向けの関連ゲームセクションは、エージェントに任せて別の作業に集中できます。

1. github.comのリポジトリを開きます。
2. **Issues**タブを選択します。
3. **New issue**を選択します。
4. **Blank issue**を選択します。
5. **Title**を`Show related games on the game details page`に設定します。
6. **Description**を次に設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create**でIssueを作成します。
8. **Assign to Copilot**を選択し、**Assign**を選択します。

数分後、最初のコメントに👀が表示され、Copilotが作業中であることが分かります。

![Copilotが作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

## まとめと次のステップ

このレッスンでは、[GitHub Copilotクラウドエージェント][copilot-agents]を確認しました。Issueを非同期でCopilotに割り当て、技術的負債の解消、新機能の作成、フレームワーク移行支援を行えます。

- コード生成用の環境をカスタマイズしました。
- 安全な操作を確認しました。
- スコープが明確なIssueの重要性を学びました。
- IssueをCopilotへ割り当てました。

次に、[カスタムエージェントの作成と使用][next-lesson]に進みます。

## リソース

- [Copilotクラウドエージェントについて][copilot-agents]
- [GitHub IssueをCopilotへ割り当てる][assign-issue]
- [クラウドエージェントセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン：カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

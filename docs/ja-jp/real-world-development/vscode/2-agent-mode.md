---
title: "演習2 - Copilotエージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数ファイルの更新、テスト実行などを必要とします。開発者は必要なファイルを特定し、変更し、テストし、デバッグし、抜けたファイルを確認し、再度更新します。この作業は複雑になりがちです。

ここでCopilotエージェントモードが役立ちます。エージェントモードはIDEでより自律的に動作し、既存プロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、発見した問題を修正します。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは異なる体験向けに設計されています。エージェントモードはIDE内でタスクを実行し、高速なフィードバックと操作を提供します。クラウドエージェントはチームメンバーと同様に非同期で動作するペアプログラマーです。

この演習では、次のことを学びます。

- Copilotエージェントモードがプロジェクトを調査し、関連ファイルを特定し、調整された変更を行う仕組み
- UIとデータ層全体で新機能を実装する方法
- マージ前にCopilotが生成した変更とテストをレビューする方法

## シナリオ

ゲーム数が増えるため、利用者がカテゴリーと発行元でフィルタリングできる必要があります。前の演習でpublishersヘルパーを追加したため、ここではエージェントモードで残りのデータ層、UI、テストを完成させます。

## Tailspin Toys Webサイトを実行する

変更前にWebサイトを確認し、現在の機能を理解しましょう。

Tailspin Toysは開発者向けテーマのボードゲームクラウドファンディングプラットフォームです。ゲーム一覧と詳細を表示します。このWebサイトはビルド時に静的HTMLをレンダリングする単一のAstroアプリです。ページはfrontmatter内でDrizzle ORM経由にローカルSQLiteデータベースへ直接アクセスし、別のバックエンドAPIやクライアントサイドUIフレームワークはありません。再利用可能なデータアクセスヘルパーは`src/lib/`にあり、インタラクションは標準DOM APIを使用する小さなスコープのAstro`<script>`で追加します。

### Webサイトを起動する

`npm run dev`タスクを使用して単一のAstro開発サーバーを起動します。

1. codespaceに戻り、前の演習の`main`ブランチにいることを確認します。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）で新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでWebサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro開発サーバーの準備ができると、次のようなURLを示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321`を開くダイアログが表示されたら、**x**で閉じます。

5. <kbd>Command</kbd>（Mac）または<kbd>Ctrl</kbd>（Windows/Linux）を押しながらターミナルの`http://localhost:4321`を選択します。

codespaceを使用している場合、localhost URLへのリンクを選択すると、Webサーバーをホストする`https://<your-codespace-name>-4321.app.github.dev/`へリダイレクトされます。

### Webサイトを確認する

主な機能は次のとおりです。

- **Home Page**: タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリーなどの詳細ページへ移動します。

## Copilotでバックログを確認する

> [!TIP]
> **Copilot Chatを開く**
>
> 演習を始める前にCodespaceへ戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。

Webサイトは機能していますが、新しい機能を追加して強化します。テンプレートからプロジェクトをセットアップするとIssueバックログが自動作成されます。GitHub Copilotに一覧表示を依頼します。

1. Chatビューのエージェント一覧から**Agent**を選択します。

   ![Chatビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から**Claude Sonnet 4.5**を選択します。

> [!CAUTION]
> このワークショップの作成者は特定モデルを推奨しているわけではありません。作成時にはClaude Sonnet 4.5を使用したため、手順に含めています。結果は比較的一貫していますが、LLMは確率的であるため提案はワークショップの説明と異なる場合があります。これは正常です。

3. 次のプロンプトでバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue**を選択してIssue一覧の取得コマンドを実行します。
5. 生成されたIssue一覧を確認します。Copilotは利用者に最も役立つものを基準に優先順位付けできます。

## 指示ファイルを確認する

エージェントにコード生成を依頼する前に、Copilotへコンテキストを提供する指示ファイルを確認します。[ユーザーインターフェイス（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)ファイルには、Webサイトへの機能追加方法に関するコンテキストがあります。

1. codespaceで`.github/instructions/ui.instructions.md`を開きます。
2. 機能追加の全体ガイダンスを確認します。
   - アーキテクチャの概要
   - コンポーネント設計、テスト可能性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzleなどファイル形式別の指示ファイルへのリンク

> [!TIP]
> 指示ファイルは、ほかの指示ファイルやプロジェクト内ファイルを参照できます。パスは指示ファイルの場所からの相対パスです。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の3つを更新します。

- データ層（`src/lib/`）のフィルタリングロジックを追加または改良する
- フィルタリング動作のテストを追加または更新する
- ゲーム一覧ページへフィルタリングUIを追加する

テストはマージ前にすべて実行して成功させる必要があります。

1. 現在のCopilot会話を続けるか、**New Chat**で新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui**を選択してUI指示ファイルを指定します。

   ![UI指示ファイル選択画面](../../../_images/ex3-select-instructions-file.png)

3. エージェント一覧で**Agent**を選択したままにします。

   ![Chatビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. モデルとして**Claude Sonnet 4.5**を選択したままにします。
5. バックログの関連Issue要件に基づいて機能実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilotがプロジェクトを調査し、データ層ヘルパー、UI、テストに関連するファイルを特定し、変更とテスト実行を始めます。

   ![プロジェクトファイルを調査するCopilot](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilotは調査、変更、テスト実行を行います。タスクとコードベースによって数分かかる場合があります。作業中はエディターに**Keep**と**Undo**が表示されます。完了後にはすべての変更で選択できます。

7. Copilotからテスト実行を求められたら**Continue**を選択します。

   ![テスト実行確認ダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. テスト失敗や一時停止が発生する場合があります。Copilotはコード生成とテストを繰り返し、エラーがなくなるまで作業します。

   ![CopilotエージェントモードのChatセッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードで問題がないか確認します。

> [!CAUTION]
> AIツールを含め、生成されたコードは常にレビューする必要があります。

10. 実行中のWebサイトをブラウザーで開き、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chatで**Keep**を選択します。

## まとめと次のステップ

この演習では、GitHub Copilotエージェントモードを使用してTailspin Toys Webサイトへ新しい機能を追加しました。

- UIとデータ層全体で新機能を実装できました。
- プロジェクトを調査し、関連ファイルを特定し、調整された変更を行いました。
- マージ前に生成された変更とテストをレビューしました。

次に[Playwright MCPサーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習：ページネーションを実装する

ゲーム数が増えるとページネーションが必要になります。学んだ手順を使用して、Copilotにページネーションの実装を依頼します。ユーザーがページサイズを選択できるか、固定値にするかなどを決め、必要なガイダンスをプロンプトに含めます。

## リソース

- [Copilot ask、edit、agentモード：機能と使い分け][choose-mode]
- [VS Codeのエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

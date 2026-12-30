---
title: "レッスン2 - 星評価を追加する：小さな成果"
description: "Copilot CLIを使用してゲームカードを小規模に変更し、転送されたブラウザーでレビューし、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLIをインストールして会話を試したので、プロジェクトに最初の変更を加えます。変更は小規模にします。ゲームの星評価はデータにすでに存在しますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次の作業を行います。

- 機能ブランチでCopilotとの集中会話を開始します。
- エージェントにプロジェクトへの小規模な変更を依頼します。
- `/diff`で変更をレビューします。
- アプリを実行し、転送されたブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toysの各ゲームには星評価が設定でき、ゲーム詳細ページにはすでに表示されています。ただし、ホームページのゲームカードにはタイトル、カテゴリー、発行元、説明しか表示されていません。ウォームアップとして、エージェントに既存の評価を各カードに表示させます。これは、小規模で自己完結した変更なので、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLIでタスクを処理する場です。Copilot appとは異なり、通常のCLI会話では専用のworktreeを作成せず、ターミナルで現在チェックアウトされているリポジトリとGitブランチを使用します。保存した会話では後から同じ議論を再開できますが、ファイルとブランチはディスク上の通常のGit状態として残ります。

会話には主に次の3要素があります。プロンプトとエージェントの応答、プロジェクトを調査・編集するエージェントのツール動作、`/diff`で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始して機能の実装を始めましょう。

1. Codespaceに戻ります。
2. ターミナルが以前のまま開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. Copilotが起動していない場合は、次のコマンドで開始します。

   ```bash
   copilot --yolo
   ```

4. スラッシュコマンド`/new`を使用し、<kbd>Enter</kbd>を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilotがプロジェクトを調査し、ゲーム詳細の表示に使用されるファイルを特定し、必要なコードを作成します。これで、Copilot CLIを使った新機能の追加が完了しました。

## 差分をレビューする

生成された変更は小規模であっても、マージ前にすべてレビューする必要があります。Copilot CLIで変更内容を確認しましょう。

1. `/diff`を入力して、変更されたファイルをすべて確認します。
2. 評価がある場合はゲームカードに数値が表示され、`starRating`が`null`の場合は`No rating yet`が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilotが実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd>を押して差分画面を終了します。

> [!NOTE]
> Copilotを含む生成AIツールは確率的で決定的ではないため、実際のコードは必ずしも完全に一致しない場合があります。特定の実装ではなく、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を想定すべきではありません。CopilotにWebサイトの起動を依頼し、Codespacesが転送したブラウザーで更新されたユーザーインターフェイス（UI）を確認しましょう。

1. Copilotにアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespacesでポート`4321`が利用可能になったら、**Open in Browser**を選択します。
3. ゲームカードに評価が5点満点で表示されることを確認します。
4. Copilotに戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次に、プルリクエスト（PR）を作成して新しいコードをプロジェクトにマージしましょう。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create`を入力します。Copilot CLIは既存のコミットをプッシュしてPRを作成し、PR URLを表示します。
3. <kbd>Command</kbd>（Mac）または<kbd>Ctrl</kbd>（Windows/Linux）を押しながら、Copilot CLIに表示されたURLを選択してPRを開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら、**Merge pull request**を選択し、マージを確定します。
6. Codespaceに戻り、`/exit`でCopilot CLIを終了します。
7. ローカルの`main`を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLIを使用して、最初の変更を完成させました。具体的には、次の作業を行いました。

- 機能ブランチでCopilotとの集中会話を開始しました。
- エージェントにゲームカードへの小規模な変更を指示しました。
- `/diff`で変更をレビューしました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初のプルリクエストを作成してマージしました。

次に、[フィルタリングIssueから開始し、PlanモードとAutopilotモードを使用][next-lesson]して、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLIコマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

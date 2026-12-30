---
title: "演習1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：エージェントモード →][next-lesson]

生成AIを使用する際にはコンテキストが重要です。タスクを特定の方法で実行する必要がある場合やCopilotに共有すべき背景情報がある場合は、そのコンテキストへ到達できるようにします。Copilotと特定のコンテキストを共有する方法はいくつかあり、その中心となるのがコード生成ガイダンスを提供する[指示ファイル][instruction-files]です。

この演習では、次の作業を行います。

- プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がリポジトリカスタム指示とパススコープ付き指示ファイルを通じてCopilotへ届く仕組みを確認します。
- 現在の指示を使用してフィルタリング用の最初のデータスライス（publishersヘルパー）を生成します。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい基準を追加します。
- 同じプロンプトを再実行し、新しい基準を生成コードに反映させます。
- 指示の更新とフィルタリングスライスを`main`へコミットし、次の演習で更新されたガイダンスを使用できるようにします。

> [!CAUTION]
> 生成コードは設定した一部の標準から外れる場合があります。Copilotは確率的に動作します。この演習の目的は、指示更新後に動作の傾向が変わることを確認することであり、出力を文字単位で一致させることではありません。

## 指示ファイル

### シナリオ

優れた開発チームには、開発手法に関するガイドラインと要件があります。Tailspin Toysにも次の基準があります。

- データ層には常に単体テストが必要です。
- UIはダークモードでモダンな外観にします。
- コードにはTSDocドキュメントコメントでドキュメントを追加します。
- 各ファイルの先頭に、ファイルが行うことを説明するコメントブロックを追加します。

指示ファイルを使用することで、Copilotがこれらの実践に沿った作業を行うために必要な情報を確実に提供できます。

### カスタム指示

カスタム指示では、コーディングスタイルと要件をCopilotが理解しやすくなるようにコンテキストと設定を提供します。コーディング規約、ライブラリ、コメントの種類を指定できます。リポジトリ全体または特定のファイル形式向けに指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のCopilotへのすべてのリクエストに送信される単一の指示ファイルです。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式向けの指示です。

> [!NOTE]
> IDEで作業する場合、指示ファイルはCopilot Chatのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilotクラウドエージェントは、コード生成時にリポジトリレベルの指示と`applyTo`frontmatterを持つ`*.instructions.md`ファイルの両方を使用します。

### 指示ファイル管理のベストプラクティス

- `copilot-instructions.md`には、構築対象、プロジェクト構成、グローバルなコーディング標準など、プロジェクトレベルのガイダンスを記述します。
- `*.instructions.md`には、単体テスト、Astroコンポーネント、データ層など、ファイル形式やタスク固有の指示を記述します。
- 自然言語を使用し、推奨するコードと避けるべきコードの例を示します。

> [!TIP]
> GitHub Copilotを使用するすべてのプロジェクトでは、堅牢な指示ファイル集を用意することをお勧めします。[UI更新][ui-instructions]や[Astro][astro-instructions]など多数のタスク向けファイルがあります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリにはコアの`copilot-instructions.md`と、各タスク向けの`*.instructions.md`ファイルが含まれています。

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。
3. `.github/instructions`フォルダーを開き、Astroファイル、Drizzleデータ層、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md`を開き、先頭の`applyTo`フィールドを確認します。
5. このプロジェクトでの単体テスト作成に固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md`を確認し、ほかの指示ファイルとプロジェクトファイルへのリンクを確認します。

> [!NOTE]
> **Code formatting requirements**セクションにはコーディング標準が記述されていますが、コード内ドキュメントはまだ必須になっていません。次の手順でTSDocドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

1. 前の演習のcodespaceに戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）で新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示更新前にCopilot Chatを使用する

> [!TIP]
> **Copilot Chatを開く**
>
> 演習を始める前にCodespaceへ戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。

カスタム指示の影響を確認するため、現在の指示ファイルを使用してプロンプトを送信します。

1. 前の演習のエディタータブを閉じます。
2. ヘルパーの配置先である`src/lib/publishers.ts`を開きます。
3. Chatビューのエージェント一覧から**Agent**を選択します。

   ![Chatビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilotがプロジェクトを調査し、ヘルパーファイルとテストを含むコード更新を適用します。
6. 提案されたヘルパーは、`db`クライアントを第1引数に取る型付き関数です。これは`.github/instructions/drizzle.instructions.md`のデータ層規約に由来します。
7. 提案されたコードにTSDocドキュメントコメントとファイルレベルのコメントヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md`を再度開きます。
2. 約27行目付近の**Code formatting requirements**セクションを探します。
3. ファイルコメントヘッダーとTSDocドキュメントコメントを追加するよう、次のMarkdownを既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md`を保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chatに戻り、**New Chat**を選択します。
2. `src/lib/publishers.ts`を開きます。
3. 以前と同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されます。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数にTSDocコメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## 指示とブランチをコミットしてプッシュする

1. 新しいターミナルウィンドウを開き、更新とヘルパー変更があることを`git status`で確認します。

   ```bash
   git status
   ```

2. 指示ファイルとCopilotが変更したヘルパー基盤をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリへプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準Issueに関連付けてPRを作成します。CopilotにGitHubツールを使用させることもできます。

1. codespaceでCopilot Chatを開き、**Agent**を選択します。
2. 指示ファイル更新に関連するIssueを検索し、現在のブランチからPRを作成するよう依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. GitHub操作を許可するプロンプトで、コマンドを確認して適切に**Allow**を選択します。
4. PR作成後、CopilotにPRをマージし、ローカルブランチを`main`へ戻して最新コードをプルするよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

GitHub Copilotを使用してプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilotが指示ファイルからコンテキストを取得する仕組みを確認し、VS CodeのCopilot Chatで次の作業を行いました。

- 現在の指示を使用してコード生成プロンプトを送信し、結果を確認しました。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、新しい標準を提案コードへ反映させました。
- 指示更新とヘルパー基盤を`main`へコミットし、次の演習で利用できるようにしました。

次に、[エージェントモード][next-lesson]でフィルタリング機能を構築します。

## リソース

- [GitHub Copilotカスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot向けカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilotの個人カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

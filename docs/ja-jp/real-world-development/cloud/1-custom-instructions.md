---
title: "演習1 - カスタム指示（クラウドエージェント）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilotクラウドエージェント →][next-lesson]

生成AIを使用する際にはコンテキストが重要です。タスクを特定の方法で実行する必要がある場合やCopilotに共有すべき背景情報がある場合は、そのコンテキストへ到達できるようにします。[指示ファイル][instruction-files]を使用すると、Copilotが何を行うかだけでなく、どのように行うかを理解できます。

この演習では、次の作業を行います。

- プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がリポジトリカスタム指示とパススコープ付き指示ファイルを通じてCopilotへ届く仕組みを確認します。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい基準を追加します。

> [!NOTE]
> VS CodeハーネスとCLIハーネスとは異なり、この演習ではbefore/afterプロンプトを実行しません。CopilotクラウドエージェントはGitHub Issue上で非同期に動作するため、リアルタイムの並行比較は困難です。クラウドエージェントが作成したプルリクエストをレビューする際に、指示ファイルの影響を確認します。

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

- `.github/copilot-instructions.md`: リポジトリ内のCopilotへのすべてのリクエストに送信される単一の指示ファイルです。プロジェクトレベルの技術スタック、構築内容、ベストプラクティス、グローバルガイダンスを記述します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式向けの指示です。TypeScriptやAstroなどの言語、UIコンポーネント、単体テストなどにガイダンスを提供できます。

> [!NOTE]
> IDEで作業する場合、指示ファイルはCopilot Chatのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilotクラウドエージェントは、コード生成時にリポジトリレベルの指示と`applyTo`frontmatterを持つ`*.instructions.md`ファイルの両方を使用します。
>
> Copilotは、AGENTS.mdやCLAUDE.mdなど、[ほかの標準を使用する指示ファイル][custom-instructions-support]もサポートします。

### 指示ファイル管理のベストプラクティス

- `copilot-instructions.md`には、構築対象、プロジェクト構成、グローバルなコーディング標準など、プロジェクトレベルのガイダンスを記述します。
- `*.instructions.md`には、単体テスト、Astroコンポーネント、データ層など、ファイル形式やタスク固有の指示を記述します。
- 自然言語を使用し、ガイダンスを明確にし、推奨するコードと避けるべきコードの例を示します。

> [!TIP]
> GitHub Copilotを使用するすべてのプロジェクトでは、堅牢な指示ファイル集を用意することをお勧めします。このプロジェクトには、[UI更新][ui-instructions]や[Astro][astro-instructions]など多数のタスク向けファイルがあります。
>
> Copilotは指示ファイルの生成も支援できます。VS Codeでは**Configure Chat → Generate Agent Instructions**、Copilot CLIでは`/init`など、利用面ごとに操作が異なります。
>
> テンプレートや開始点を探す場合は、指示ファイル、カスタムエージェントなどのリソースがある[awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリには、コアの`copilot-instructions.md`と、各タスク向けの`*.instructions.md`ファイルが含まれています。エディターまたはGitHubのWeb UIで確認します。

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。**Code standards**内の**GitHub Actions Workflows**ガイダンスにも注目してください。
3. `.github/instructions`フォルダーを開き、Astroファイル、Drizzleデータ層、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md`を開き、先頭の`applyTo`フィールドを確認します。これはリポジトリルートからのglobで、指示を適用するファイルを決定します。たとえば`**/*.test.ts`に一致するすべてのTypeScriptテストファイルに適用されます。
5. このプロジェクトでの単体テスト作成に固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md`を開き、末尾までスクロールします。`unit-tests.instructions.md`などのほかの指示ファイルやプロジェクトファイルへのリンクを確認します。これにより大きな指示セットを再利用可能な小さなファイルに分割し、コード生成時にCopilotが参照する例を指定できます。

> [!NOTE]
> `copilot-instructions.md`の**Code formatting requirements**セクションにはコーディング標準が記述されていますが、コード内ドキュメントはまだ必須になっていません。次の手順でTSDocドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で行う編集は1つです。ドキュメントをTSDocドキュメントコメントとファイルレベルのコメントヘッダーとしてコード内に記述するプロジェクト全体のルールを追加します。クラウドエージェントは後の演習で割り当てるIssueに取り組む際に、このルールを読み込みます。

作業前にブランチを作成します。

1. codespaceのターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md`はCopilotへプロジェクトレベルの情報を提供するために設計されています。リポジトリのコーディング標準を文書化し、より適切なコード提案を得られるようにします。

1. `.github/copilot-instructions.md`を再度開きます。
2. 約27行目付近の**Code formatting requirements**セクションを探します。コーディング標準は記述されていますが、コード内ドキュメントのルールがないため、生成されたヘルパーにドキュメントコメントがありません。
3. 既存の標準の直下に、ファイルコメントヘッダーとTSDocドキュメントコメントを追加するようCopilotに指示する次のMarkdownを追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md`を保存します。

> [!TIP]
> リポジトリレベルの指示（`.github/copilot-instructions.md`）はグローバルガイダンス、`*.instructions.md`は特定の言語、ファイル形式、タスク向けです。リポジトリ全体の標準にはリポジトリレベルのファイルを使用します。

## 指示の更新をコミット、プッシュ、マージする

クラウドエージェントはIssueの対象ブランチから指示ファイルを読み込みます。次の演習でCopilotにIssueを割り当てると、Copilotは`main`からブランチを作成するため、指示の変更を`main`に反映させる必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで`custom-instructions-cloud`から`main`へのプルリクエストを作成してマージします。次の演習で割り当てられたIssueに取り組む際、クラウドエージェントはこの指示を読み込みます。

> [!TIP]
> このワークショップでは`main`で直接作業したい場合は、ブランチ作成を省略して`main`にコミットできます。ブランチ手順は、実際のプロジェクトでの作業方法を再現するためのものです。

## まとめと次のステップ

Copilotが指示ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加しました。クラウドエージェントが生成する以降のプルリクエストで、この標準が適用されます。

次に、[Copilotクラウドエージェントに最初のIssueを割り当てます][next-lesson]。

## リソース

- [GitHub Copilotカスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot向けカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

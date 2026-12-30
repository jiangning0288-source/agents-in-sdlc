---
title: "レッスン4 - カスタム指示でCopilotを操作する"
description: "リポジトリの指示を確認し、ドキュメント標準を追加し、フィルタリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成AIを使用する際には、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスをCopilotから利用できるようにする必要があります。[指示ファイル][instruction-files]では、必要なコードだけでなく、コードの構造方法も記述できます。フィルタリングを構築したので、Copilotが使用した指示を確認し、ドキュメント標準を追加し、コードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリの指示とパススコープ付き指示ファイルがエージェントにどのように渡されるかを確認します。
- コーディング標準が守られるように指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームには、開発手法に関するガイドラインと要件があります。Tailspin Toysにも次の基準があります。

- コメントはコードの言い換えではなく、意図や分かりにくい判断理由を説明します。
- `db/`と`src/lib/`のエクスポートされた関数は、TSDoc/JSDocで目的、パラメーター、戻り値を文書化し、該当する場合は注入可能な`db`引数も含めます。
- 再利用可能なAstroコンポーネントは`Props`契約を文書化し、関連コードを変更した場合はコメントも更新します。
- 既存のフォーマットとlintガイドラインを維持します。

指示ファイルを使用することで、Copilotがこれらの実践に沿った作業を行うために必要な情報を確実に提供できます。

## 指示ファイル

カスタム指示では、コンテキストと設定をCopilotに提供し、コーディングスタイルや要件を理解しやすくできます。この強力な機能は、Copilotの提案やコードスニペットを目的に合ったものへ方向付けるのに役立ちます。コーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定できます。リポジトリ全体の指示や、特定のファイル形式向けのタスクレベル指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のCopilotへの**すべての**リクエストに送信される単一の指示ファイルです。ほとんどのリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すでに一式の指示ファイルが含まれています。変更による影響を見る前に、現在の内容を確認しましょう。

1. Codespaceに戻ります。
2. Codespacesエディターで（ターミナルではなく）`.github/copilot-instructions.md`を開きます。
3. プロジェクトの簡潔な説明とコーディングガイダンスを確認します。これらの指示は、このリポジトリ内でCopilotとやり取りするすべての場面に適用されます。
4. `.github/instructions`フォルダーを開いてファイルを確認します。Astroファイル、Drizzleデータ層、テストなどの指示があることを確認してください。
5. `.github/instructions/unit-tests.instructions.md`を開きます。先頭の`applyTo`フィールドに注目します。どのファイルに指示を適用するかを決めるglobを指定しています。
6. `.github/instructions/drizzle.instructions.md`を開き、他の指示ファイルと既存のプロジェクトファイルへのリンクを確認します。これにより、大きな指示セットを再利用可能な小さなファイルに分割し、Copilotに従うべき例を示せます。

## チームのガイドラインに合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。新しく生成するTypeScriptにTSDocコメントを追加するよう、コアの`copilot-instructions.md`ファイルを変更しましょう。

1. `.github/copilot-instructions.md`で、約35行目付近にある**Code formatting guidance**セクションを探します。
2. 次の内容を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイドラインを使用する

Copilot CLIは会話開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルタリング会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを適用します。

1. フィルタリング会話が開いている場合は、`/exit`を入力して終了します。Copilot CLIは会話を自動的に保存します。
2. `game-filters-cli`ブランチのリポジトリルートから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   メッセージが表示されたらフィルタリング会話を選択し、`game-filters-cli`ブランチがチェックアウトされていることを確認します。
3. Copilotに更新したガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff`を入力し、変更されたTypeScriptファイルを確認します。新しく生成されたTSDocコメントに注目し、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLIが指示ファイルからコンテキストを取得する仕組みを確認し、新しい基準を機能に適用しました。具体的には、次の作業を行いました。

- リポジトリの指示とパススコープ付き指示ファイルがエージェントにどのように渡されるかを確認しました。
- コーディング標準が守られるように指示ファイルを更新しました。
- コードに対する指示ファイルの影響を確認しました。

次に、[再利用可能なquality-checksスキルをカスタマイズして実行][next-lesson]し、lintとテストを一貫して実行します。

## リソース

- [Copilot CLI向けカスタム指示の追加][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

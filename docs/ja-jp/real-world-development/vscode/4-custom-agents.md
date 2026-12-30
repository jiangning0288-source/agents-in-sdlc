---
title: "演習4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilotの[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門AIアシスタントを作成できます。リポジトリの`.github/agents`フォルダー内のMarkdownファイルでエージェントを定義すると、対象の作業を効果的に実行するための指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を提供できます。

カスタムエージェントは`.github/agents`または`~/.copilot/agents`のMarkdownファイルで定義します。各ファイルには、少なくとも`name`と`description`を含むYAML frontmatterの後に、動作、専門性、指示を定義するMarkdownプロンプトを記述します。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]は、両方とも主にMarkdownファイルで定義します。分け方として、カスタムエージェントを作業者、スキルをツールと考えると分かりやすいです。カスタムエージェントは独自のコンテキストウィンドウを持ち、作業の一環としてスキルやほかのエージェントをオーケストレーションできます。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toysは、視覚的能力や好みに関係なく、クラウドファンディングプラットフォームをすべてのユーザーが利用できるようにすることに取り組んでいます。テキストと背景のコントラスト不足により、一部のユーザーが現在のダークテーマを読みにくいとフィードバックがあります。デザインチームは、ユーザーがオン・オフできるハイコントラストモードの実装を依頼しました。

この演習では、次の作業を行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- Copilot Chatでアクセシビリティエージェントを使用してハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容をレビューし、Copilotをどのように操作するかを理解しましょう。

Codespaceに戻り、ターミナルを開いてアクセシビリティ作業用の`main`から新しいブランチを作成します。演習3のフィルタリングPRとは別に管理します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md`を開きます。
2. `name`フィールドと`description`フィールドを含むYAML frontmatterを確認します。

> [!CAUTION]
> カスタムエージェントでは、`name`と`description`を含むfrontmatterが必須です。

3. 次のセクションを確認します。
   - アクセシブルなWebサイト向けコード生成時の主要な責務
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScriptのコード例
   - 一般的な落とし穴と誤り

## Copilot Chatでカスタムエージェントを使用する

VS Codeは`.github/agents`で定義されたすべてのカスタムエージェントをCopilot Chatのエージェント選択リストに表示します。カスタムエージェントを選択すると、そのエージェントの指示とツールにスコープされた会話になります。

> [!TIP]
> **Copilot Chatを開く**
>
> 演習を始める前にCodespaceへ戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。

1. エージェント一覧で**Agent**を選択します。

   ![Chatビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. Chatビュー下部のエージェント一覧を開きます。
3. 利用可能なエージェントから**Accessibility agent**を選択します。
4. アクセシビリティエージェントへ次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chatが作業を開始し、コードベースを調査して変更案を提示し、プロジェクトファイルへ編集を適用します。
6. 編集が適用されると、**Files changed**インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> 作業には数分かかる場合があります。CopilotはAstroコンポーネント、CSS、関連テストなどの既存ファイルを実際に変更します。

次の演習で進行中の作業をレビューし、操作します。

## まとめと次のステップ

このレッスンでは、特定のタスクと領域に合わせた専門AIアシスタントであるGitHub Copilotの[カスタムエージェント][custom-agents]を確認しました。

- カスタムエージェントの定義方法
- Copilot Chatのエージェントモードでカスタムエージェントを使用する方法

次に、[エージェントの作業を監視し操作][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Codeのカスタムエージェント][custom-agents-vscode]
- [カスタムエージェント設定][custom-agents-config]
- [awesome-copilotのカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン：Playwright MCPサーバーで機能をテストする][previous-lesson] | [次のレッスン：エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents

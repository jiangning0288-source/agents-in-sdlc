---
title: "演習3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilotの[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門AIアシスタントを作成できます。リポジトリの`.github/agents`フォルダー内にMarkdownファイルでエージェントを定義すると、対象の作業を効果的に実行するための指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識をCopilotに提供できます。チームの専門知識を再利用可能なエージェントとしてコード化できます。たとえば、[WCAG][wcag]準拠を強制するアクセシビリティエージェント、セキュアコーディングを実施するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどがあります。

カスタムエージェントは、プロジェクトの`.github/agents`フォルダーまたはグローバルの`~/.copilot/agents`にMarkdownファイルで定義します。各ファイルには、少なくとも`name`と`description`を含むYAML frontmatterの後に、エージェントの動作、専門性、指示を定義するMarkdownプロンプトを記述します。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主にMarkdownファイルで定義し、AIへの操作方法を指示します。分け方として、**カスタムエージェント**を作業者、**スキル**をツールと考えると分かりやすいです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルやほかのエージェントをオーケストレーションできます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビュー・更新します。その作業で、プルリクエストワークフロースキルやテスト実行・管理スキルなどを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AIの場合と同様に、テストと反復を通じて環境とシナリオに適した方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントでは次のことを確認します。

- カスタムエージェントの定義方法
- カスタムエージェントへのタスク割り当て

## シナリオ

Tailspin Toysは、視覚的能力や好みに関係なく、クラウドファンディングプラットフォームをすべてのユーザーが利用できるようにすることに取り組んでいます。最近のユーザーからのフィードバックでは、テキストと背景のコントラスト不足により、一部のユーザーが現在のダークテーマを読みにくいと感じていることが分かりました。このアクセシビリティ課題に対応するため、デザインチームはユーザーが切り替えできるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使用して機能を生成します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容をレビューし、Copilotをどのように操作するかを理解しましょう。

Codespaceに戻り、アクセシビリティカスタムエージェントファイルを確認します。

1. `.github/agents/accessibility.md`を開きます。
2. `name`フィールドと`description`フィールドを含むYAML frontmatterを確認します。

> [!CAUTION]
> カスタムエージェントでは、`name`と`description`を含むfrontmatterが必須です。

3. 次のセクションを確認します。
   - アクセシブルなWebサイト向けコード生成時の主要な責務
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScriptのコード例
   - 一般的な落とし穴と誤りの一覧

## Issueを作成して割り当てる

ミッションコントロールは、ご利用の環境ですべてのエージェントを操作する中心的な場所です。Copilotクラウドエージェントにタスクを割り当て、タスクを監視し、方向を修正したり追加ガイダンスを提供したりできます。ハイコントラストモードの作成タスクを割り当てましょう。

1. リポジトリを開きます。
2. Issuesタブを選択します。
3. **New issue**を選択して新しいIssueダイアログを開きます。
4. **Blank issue**を選択して新しいIssueを作成します。
5. **Title**を`Add high contrast mode to website`に設定します。
6. **Description**を次のように設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create**を選択してIssueを作成します。
8. 右側の**Assign to Copilot**を選択して割り当てダイアログを開きます。
9. カスタムエージェント一覧から**Accessibility agent**を選択します。

    ![カスタムエージェントとAccessibilityがハイライトされたクラウドエージェント割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign**を選択します。
11. Copilotがバックグラウンドでタスクの作業を開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクと領域に合わせた専門AIアシスタントであるGitHub Copilotの[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントでは、チームの専門知識と基準を再利用可能なエージェントとして定義し、特定の作業をより効果的に実行するようCopilotを操作できます。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法
- カスタムエージェントへのタスク割り当て

Copilotがハイコントラストモードの実装を進めている間、ミッションコントロールから[エージェントセッションの監視と操作][next-lesson]に注目を移します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用するための準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使用するための準備][enterprise-custom-agents]

---

| [← 前のレッスン：GitHub Copilotクラウドエージェント][previous-lesson] | [次のレッスン：エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

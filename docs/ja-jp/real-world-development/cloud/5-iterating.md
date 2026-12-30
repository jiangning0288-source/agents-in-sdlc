---
title: "演習5：GitHub Copilotの作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

これまで、ユーザー体験の改善と機能追加に関連する複数のタスクでGitHub Copilotを使用しました。ドキュメントの追加、デザインチーム向けの関連ゲーム機能、ハイコントラストモードとライトモード切り替えを含むアクセシビリティ機能を依頼しました。コード変更を確認し、必要に応じてCopilotへフィードバックして改善を依頼します。

### シナリオ

生成AIを導入しても、ソフトウェア設計とDevOpsの基本は変わりません。生成されたコードは常にレビューし、通常のDevOpsプロセスを実行します。チームへのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関するGitHub Copilotの提案を確認しましょう。

## セキュリティとGitHub Copilotクラウドエージェント

クラウドエージェントは監督なしで非同期にタスクを実行するため、安全性を確保する制約があります。

- Copilotはリポジトリへの読み取り権限を持ち、書き込み権限はコード作業に使用するブランチだけに限定されます。
- クラウドエージェントはGitHub Actions内で別の一時的な環境を作成して実行します。
- GitHub Actionsワークフローは実行前に人間の承認が必要です。
- 外部リソース、MCPサーバーを含むへの[デフォルトのアクセスは制限][agent-firewall]されます。

## 生成されたドキュメントをレビューする

GitHub Copilotクラウドエージェントが生成した最初のプルリクエスト（PR）、コードへのドキュメント追加を確認します。github.comの標準的なPRインターフェイスを使用します。

> [!NOTE]
> PRを確認すると、GitHub Copilotがファイアウォールにブロックされた警告が表示される場合があります。これは想定された動作です。外部MCPサーバーへの呼び出しを含む外部リソースへのアクセスはデフォルトで制限されています。[クラウドエージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.comのリポジトリに戻ります。
2. **Pull Requests**を選択して一覧を開きます。
3. **Add missing documentation**などのタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilotがまだ作業中の場合、プルリクエストには**[WIP]**フラグが付いています。完了するまで数分待つか、休憩して振り返ってください。

4. プルリクエストの準備ができたら、**Files changed**タブを選択して変更をレビューします。

    ![Files changedタブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成されたTSDocドキュメントコメントなどを含む更新コードを確認します。TSDocコメント、TypeScript規約、コメントヘッダーが演習2の冒頭で確認したカスタム指示ファイルに由来していることを確認します。
6. 更新内容に問題がないことを確認したら、**Conversation**タブに戻ります。
7. 一部のワークフローが承認待ちになっている場合があります。
8. ワークフローが承認待ちの場合は、**Approve and run workflows**を選択します。

   ![ワークフロー承認と実行](../../../_images/shared-approve-workflows.png)

9. PRのチェックセクションでワークフローがキューに入り、単一のAstroアプリのプロジェクトチェックが成功することを確認します。

## GitHub Copilotへ変更を依頼する

プルリクエストでのCopilotとの作業は一方向ではありません。チームメンバーと同様にPR内のコメントやコードのインラインコメントで`@copilot`をメンションできます。Copilotはコメントを確認して対応セッションを開始します。結果は非決定的なため、依頼内容は固定できません。依頼例は次のとおりです。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScriptファイルとAstroファイルにTSDocドキュメントコメントを追加する。
- Astroアプリ構成を説明するREADMEを作成する。

1. 生成されたドキュメントの変更を依頼し、ほかのユーザーと同様に**@copilot**をタグ付けします。
2. **View Session**を選択してCopilotが更新を実行する様子を確認します。
3. **Back to pull request**を選択してPRに戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. 変更完了後、新しいコミットがPRに追加されます。
5. **Files changed**タブで変更を確認します。

満足するまで反復できます。満足したらPRをドラフトからレビュー可能な状態に変更し、`main`ブランチへマージします。

![PRをレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示するIssueの解決用にCopilotが生成したPRを確認します。

1. GitHub.comのリポジトリを開きます。
2. **Pull Requests**タブを選択します。
3. **Show related games on the game details page**などのタイトルのPRを選択します。
4. **Files changed**タブで生成されたコードを確認します。
5. 問題がないことを確認したら、**Conversation**タブに戻ります。
6. ワークフローが承認待ちの場合は、**Approve and run workflows**を選択します。
7. チェックが成功することを確認します。
8. オプションでCodespaceでブランチを切り替えて関連ゲーム機能を手動テストできます。`<branch-name>`をCopilotが作成したブランチ名（例：**copilot/fix-8**）に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントで実装された機能を確認します。このPRには、演習3で割り当てたハイコントラストモードと、演習4でミッションコントロールから依頼したライトモードの両方が含まれます。

1. リポジトリを開きます。
2. **Pull Requests**タブを選択します。
3. **Add high contrast mode to website**などのタイトルのPRを選択します。
4. **Files changed**タブで生成されたコードを確認します。
5. 次の点に特に注意して実装をレビューします。
   - モード切り替え用トグルUI
   - ユーザー設定の永続化にlocal storageを使用しているか
   - ハイコントラストモードとライトモードのCSSやスタイル変更
   - ARIAラベル、キーボードナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理するJavaScript/TypeScriptコード
6. 問題がないことを確認したら、**Conversation**タブに戻り、ワークフロー承認が必要な場合は承認します。
7. オプションでCodespaceでブランチを切り替え、ブラウザーでハイコントラストモードとライトモードの切り替え、ページ再読み込み後の設定保持をテストします。

アクセシビリティの懸念や改善点がある場合は、前のPRと同様にコメントで**@copilot**をタグ付けして更新を依頼できます。

## オプション演習：委任を続ける

クラウドエージェントは、実際のバックログ項目を任せてほかの作業に集中できる場合に最適です。リポジトリにIssueを追加してCopilotへ割り当てます。

- ゲーム詳細ページに支援者向けの関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

クラウドエージェントハーネスを完了しました。これらのレッスンで次の作業を行いました。

- リポジトリに含まれるカスタム指示ファイルを確認し、クラウドエージェントの出力への影響を確認しました。
- IssueをCopilotクラウドエージェントに割り当て、環境セットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使用し、ハイコントラストモードとライトモード切り替えを追加しました。
- Copilotエージェントページをミッションコントロールとして使用し、アクセシビリティセッションを監視・操作しました。
- クラウドエージェントのプルリクエストをレビューして反復改善し、変更を依頼してワークフローを承認しました。

## レビューと次のステップ

クラウドエージェントハーネスを完了しました。ほかのハーネスと組み合わせることで学習を広げられます。

- 🖥️ **[VS Codeハーネス](../../vscode/)**: IDEからCopilot ChatのエージェントモードとMCP統合を確認します。
- 💻 **[CLIハーネス](../../cli/)**: ターミナルからレビュー済みの変更を2件作成し、Planモード、Autopilotモード、エージェントスキル、QAカスタムエージェント、Playwright MCP、Agent Merge、オプションのクラウド委任を使用します。

ご自身のリポジトリで次のアイデアを試してください。

- リファクタリングまたはテストカバレッジ向けのIssueをクラウドエージェントに割り当てます。
- 別の領域向けカスタムエージェントを作成します。
- 別のスタック向けに`copilot-setup-steps.yml`を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilotエージェントについて][copilot-agents]
- [GitHub IssueをCopilotへ割り当てる][assign-issue]
- [クラウドエージェントセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [クラウドエージェントファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン：エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

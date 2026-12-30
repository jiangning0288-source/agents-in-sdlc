---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilotアプリを使用してPagesワークフローを設定し、プルリクエストをレビューし、公開中のSpace Quizを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使用して、Space Quizを公開します。Copilotはワークフローの準備とデプロイ手順の案内を支援できますが、変更内容をレビューし、サイトが公開されていることを確認する責任は引き続き皆さんにあります。

このレッスンでは、次の作業を行います。

- CopilotにGitHub Pagesへのデプロイ設定を依頼します。
- マージ前にワークフローとプルリクエストをレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space QuizはすでにGitHubリポジトリにありますが、利用者が簡単に試せる方法が必要です。単一ファイルのサイトをGitHub Pagesで公開すると、サーバーやランタイム依存関係を追加せずに、公開URLから利用できるようになります。

## デプロイをCopilotに準備してもらう

> [!WARNING]
> プルリクエストを作成すると、コードのコミットとプッシュが行われる場合があります。このプロンプトを送信する前に、承認設定とデプロイ先リポジトリを確認してください。**すべて承認**を使用している場合は、個別の確認プロンプトが表示されない可能性があります。

Copilotアプリで `space-quiz` セッションを開き、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリにREADMEがない場合だけ、READMEが追加されたことを確認します。
2. プルリクエストの変更をレビューします。ワークフローのビルド、デプロイ手順、トリガー、権限も確認します。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストチェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みのプルリクエストのマージ、リポジトリのPages設定変更、サイトの公開を承認するものです。レビューとリポジトリ、プルリクエストの確認が完了してから送信してください。承認設定により、さらに確認プロンプトが表示されずにこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューしたプルリクエストの番号に置き換えてから、次の別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされたspace-quizのプルリクエスト、Build website、Upload artifact、Deploy to Pagesの手順を含む成功したGitHub ActionsのDeploy website実行、ライブ中のSpace Quiz（yourname.github.io/space-quiz/）を示す3段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actionsのデプロイ実行が成功するまで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesを有効にできない場合やプルリクエストをマージできない場合は、提示された具体的な手順に従います。デプロイが成功し、公開サイトが読み込まれるまで、タスクは完了したとはみなさないでください。

## まとめと次のステップ

Space Quizは公開サイトとして利用できるようになり、エージェントの報告だけに頼らずにデプロイを確認しました。[レッスン13：レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/

---
title: "演習3 - Playwright MCPサーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：エージェントモード][previous-lesson] · [次のレッスン：カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCPサーバー**を接続し、Copilotに実ブラウザーを操作させてテストしてもらいます。続いてブランチを公開し、PRを作成します。

この演習では、次の作業を行います。

- Model Context Protocol（MCP）の概要と、MCPサーバーがCopilotへ新しいツールを提供する仕組みを学びます。
- ワークスペースにPlaywright MCPサーバーを追加します。
- Copilotにブラウザーでフィルタリング機能を手動テストさせます。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol（MCP）とは

エージェントモードはエディターの外へアクセスできることで強力になります。Model Context Protocol（MCP）はCopilotが外部へ接続する標準的な方法です。

![エージェントモード、コンテキスト、LLM、MCPサーバーやVS Code拡張機能から提供されるツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AIエージェントが外部ツールやサービスと通信する方法を提供します。MCPを使用すると、リアルタイムで通信し、リソースから最新情報へアクセスし、ツールを使ってユーザーに代わって操作できます。

ツールとリソースはMCPサーバー経由でアクセスします。MCPサーバーはAIエージェントと外部ツール・サービスの橋渡し役です。サーバーごとに、エージェントが利用できるツールとリソースのセットが異なります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHubリポジトリ管理APIへのアクセスを提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwrightによるブラウザー自動化機能を提供します。

GitHubは[MCPレジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> MCPサーバーはプロジェクトのほかの依存関係と同じように扱ってください。ソースコードを確認し、公開元を検証し、セキュリティ影響を検討してください。

## MCP設定を確認する

`.vscode/mcp.json`には、このVS Codeワークスペースで利用可能なMCPサーバーが設定されています。

1. codespaceで`.vscode/mcp.json`を開きます。
2. 次の`github`サーバーが設定済みであることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

前の演習でGitHub Issueバックログを読み込めたのは、このエントリがテンプレートに含まれているためです。[リモートGitHub MCPサーバー][remote-github-mcp-server]を使用するため、ローカルインストールは不要です。

## Playwright MCPサーバーを追加する

`github`に加えて`playwright`を追加します。[Playwright MCPサーバー][playwright-mcp-server]は、Copilotが制御できるブラウザーを提供します。

1. `.vscode/mcp.json`に次の`playwright`エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの`github`サーバーとは異なり、`playwright`は**ローカル**サーバーです。VS Codeが`npx @playwright/mcp@latest`を実行して起動します。`--headless`は表示ウィンドウなしでブラウザーを実行します。

> [!NOTE]
> Tailspin Toysプロジェクトではend-to-endテストにPlaywrightを使用しているため、ブラウザーが通常すでにインストールされています。ブラウザーが不足している場合は、`npx playwright install chromium`を実行してください。

## サーバーを起動して信頼する

VS CodeはMCPサーバーをオンデマンドで起動します。初めてツールが必要になった際に起動し、信頼確認を求めます。

1. `.vscode/mcp.json`の`playwright`エントリ上に表示される**Start**アクションを選択し、サーバーを起動して設定を確認します。
2. 信頼確認が表示されたら設定を確認し、サーバーを信頼して起動できるようにします。

## フィルタリング機能をテストする

[Playwright MCPサーバー][playwright-mcp-server]は、Copilotに実ブラウザーを提供します。次のプロンプトで機能を検証します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

CopilotはPlaywright MCPサーバー経由でブラウザーを起動し、各ステップを実行し、結果を報告します。

> [!NOTE]
> テスト対象のアプリは`http://localhost:4321`で起動している必要があります。ブラウザーのダウンロードが必要な場合は、`npx playwright install chromium`を実行してください。

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたら、チームがレビューできるPRを作成します。まず`filtering-vscode`ブランチを公開します。

1. codespaceの**Source Control**パネルでCopilotが行った変更を確認します。
2. **+**アイコンで変更をステージします。
3. **Sparkle**ボタンでコミットメージを生成します。

   ![変更を示すSource Controlパネル](../../../_images/ex3-source-control-changes.png)

4. **Publish**を選択してブランチをリポジトリへプッシュします。

## プルリクエストを作成する

1. Copilot Chatパネルで**New Chat**を選択します。
2. エージェント一覧で**Agent**を選択します。
3. CopilotにPRの作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて**Continue**を選択し、CopilotにGitHub操作を許可します。
5. CopilotがIssueを検索してPRを作成することを確認します。
6. 生成されたリンクを選択してPRをレビューします。まだマージしないでください。

## まとめと次のステップ

この演習では、次の作業を行いました。

- MCPとMCPサーバーによるCopilotの拡張を学びました。
- Playwright MCPサーバーをワークスペースへ追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業のPRを作成しました。

次に、アクセシビリティレビューなどの集中タスクを効率化する[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS CodeのMCPサーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration

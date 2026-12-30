---
title: "レッスン6 - Playwright MCPで機能を検証する"
description: "Copilot CLIでPlaywright MCPを確認または設定し、ブラウザーでフィルタリング機能を調査します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書くこと以外にも必要な作業があります。データや外部サービスを扱い、Copilotが利用できる追加の自動化も組み込む必要があります。そのためにMCPサーバーが使用されます。MCPサーバーにより、CopilotはCLIの組み込み機能を超えて、より多くのツールとサービスを利用できます。

このレッスンでは、次の作業を行います。

- Model Context Protocol（MCP）の概要と、Copilot CLIでの使用方法を理解します。
- Playwright MCPサーバーがまだ利用できない場合は追加します。
- エージェントにブラウザーを操作させ、フィルタリング機能を調査してもらいます。

## シナリオ

単体テストやend-to-endテストは重要ですが、UIの更新を検証するには実際にUIを操作する必要があります。Copilotに一般ユーザーと同じ方法でWebサイトを操作させることで、変更の検証を自動化し、更新が期待どおりに動作するかの確信を高めます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AIエージェントが外部ツールやサービスと通信する方法を提供します。MCPを使用すると、AIエージェントは外部ツールやサービスとリアルタイムで通信できます。これにより、最新の情報へアクセスし、ユーザーに代わって操作を実行できます。

これらのツールとリソースにはMCPサーバー経由でアクセスします。MCPサーバーはAIエージェントと外部ツール・サービスの橋渡し役です。MCPサーバーごとに、AIエージェントが利用できるツールとリソースのセットが異なります。

代表的な既存MCPサーバーには次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHubリポジトリ、Issue、プルリクエストを管理するAPIへのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwrightを使用したブラウザー自動化機能を提供します。

ほかにも多くのMCPサーバーがあります。GitHubはエコシステムの発見と貢献を促進する[MCPレジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCPサーバーはプロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCPサーバーを追加する

Playwright MCPサーバーがまだ利用できない場合は追加し、Copilotが一般ユーザーと同じ方法でWebサイトを操作できるようにします。

> [!NOTE]
> Playwright MCPがCopilot CLIですでに設定されている場合は、このセットアップ手順を省略して次のセクションに進んでください。

1. Codespaceに戻ります。
2. Copilot CLIで次のコマンドを入力し、MCPサーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前には`playwright`を入力してから、<kbd>Tab</kbd>を押します。
4. <kbd>Enter</kbd>を押してサーバータイプが**STDIO**であることを確認し、続けて<kbd>Tab</kbd>を押します。
5. 次のコマンドを**Command**ダイアログに貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して、新しいMCPサーバーを保存します。
7. <kbd>Esc</kbd>を押してMCPダイアログを終了します。

## Playwright経由でCopilotに機能を調査させる

これまで手動で機能の動作を確認しました。ここでは、Copilotで利用できるPlaywright MCPサーバーを使用して同じ確認を行います。

1. 次のプロンプトを使用して、Playwright MCPサーバーで機能を検証するようCopilotに依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilotは通常、必要なMCPサーバーを自動的に判断するため、明示的に指示する必要はありません。ただし、使用すべきツールが分かっている場合は、方向を示すことも有効です。より一貫した結果を得やすくし、トークンの無駄も減らせます。

2. Copilotがブラウザーで実行する各手順を確認し、機能が正しく動作するかを検証します。
3. レポートを読み、すべて期待どおりに動作することを確認します。

Copilotはサーバーを起動し、PlaywrightでWebサイトを操作し、サーバーを停止し、レポートを提供します。

## まとめと次のステップ

Copilot CLIから実際のブラウザーでPlaywright MCPサーバーを使用し、機能を調査できました。振り返ると、次の作業を行いました。

- Model Context Protocol（MCP）とは何か、Copilot CLIでどのように使用するかを学びました。
- Playwright MCPサーバーが利用できない場合は追加しました。
- エージェントにブラウザーを操作させ、フィルタリング機能を調査してもらいました。

次に、スキルとブラウザーツールを専門的な役割で統合する[QAカスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLIにMCPサーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

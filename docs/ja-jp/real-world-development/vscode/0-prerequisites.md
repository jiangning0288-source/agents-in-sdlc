---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Codeの演習を始める前に、環境を準備します。Tailspin Toysリポジトリのコピーを作成し、作業用の[codespace][codespaces]を起動し、エディターでGitHub Copilot Chatが利用可能であることを確認します。

## ラボリポジトリをセットアップする

作成するコード用にリポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間ずっと使用します。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの**Use this template**ボタンを選択し、**Create a new repository**を選択してリポジトリのコピーを作成します。

    ![Use this templateボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoftが主催するイベントの一環として参加している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilotへアクセスできる組織にリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。ラボの後の手順で使用します。

> [!NOTE]
> **バックログの準備が完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub Issueのバックログが自動的に作成されます。ワークショップ全体でこれらのIssueを使用します。ご自身でIssueを作成する必要はありません。

## codespaceを作成する

次に、codespaceを使用してラボ演習を完了します。

[GitHub Codespaces][codespaces]は、ブラウザーからコードの作成、実行、デバッグを行えるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全なIDEを提供します。

1. 新しく作成したリポジトリを開きます。
2. 緑色の**Code**ボタンを選択します。

    ![Codeボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces**タブを選択し、**+**ボタンで新しいCodespaceを作成します。

    ![新しいcodespaceを作成する](../../../_images/ex0-create-codespace.png)

codespaceの作成には数分かかる場合がありますが、すべてのサービスを手動でインストールするよりも大幅に短時間です。この間、次の演習で取り上げるGitHub Copilotのほかの機能を確認して構いません。

> [!CAUTION]
> 後の演習でこのcodespaceに戻ります。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップはcodespaceまたはローカルの[dev container][dev-containers]で実行できます。どちらでもスムーズに作業できるよう必要な前提環境が確保されます。ローカルで実行する場合は、クローンしたリポジトリをVS Codeで開き、プロンプトが表示されたら**Reopen in Container**を選択してください。VS Codeがcodespaceと同じdev containerを構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chatとエージェントモードを使用する

GitHub Copilot Chatのエージェントモードへアクセスするには、IDEにGitHub Copilot Chat拡張機能をインストールします。GitHub Codespaceを使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat拡張機能がインストールされていない場合は、[Visual Studio Code Marketplaceからインストール][copilot-chat-extension]できます。またはVisual Studio Codeで拡張機能ビューを開き、**GitHub Copilot Chat**を検索して**インストール**を選択します。

拡張機能をインストールしたら、GitHub Copilotを有効にするためにGitHubアカウントで認証が必要になる場合があります。

1. codespaceに戻ります。
2. エディターの右側にCopilot Chatが表示されていない場合は、codespace上部の**Copilot Chat**アイコンを選択します。
3. Copilot Chatウィンドウに「Hello world」のようなメッセージを入力し、Enterキーを押します。Copilot Chatが起動します。
4. 認証していない場合は、GitHubアカウントへのサインインを求められます。指示に従って認証します。

    ![Copilot Chat認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chatウィンドウが表示されます。

## まとめ

ラボリポジトリのコピーを作成し、コードの作成を開始するときに使用するcodespaceの作成を開始しました。

## 次のステップ

Copilotの活用を始めます。[演習1 - カスタム指示][next-lesson]に進み、プロジェクトの規約をCopilotに教えます。

## リソース

- [GitHub Codespacesの概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces入門][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/

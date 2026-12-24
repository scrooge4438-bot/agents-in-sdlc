---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、準備を整える必要があります。Tailspin Toys リポジトリのコピーを作成し、作業に使用する [codespace][codespaces] を起動し、エディターで GitHub Copilot Chat が動作していることを確認します。

## ラボ用リポジトリをセットアップする

作成するコード用にリポジトリのコピーを作成するには、[テンプレート][template-repository] からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める際に使用します。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template] に移動します。
2. ラボ リポジトリ ページで **このテンプレートを使う** ボタンを選択し、自分用のリポジトリのコピーを作成します。続いて **新しいリポジトリを作成** を選択します。

    ![このテンプレートを使うボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織で新しいリポジトリを作成できます。

    ![リポジトリ テンプレートの設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) をメモします。このラボの後半で参照します。

> [!NOTE]
> **バックログの準備が完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動的に作成されます。このワークショップではその issue を使用します。issue を自分で作成する必要はありません。

## Codespace を作成する

次に、codespace を使ってラボの演習を行います。

[GitHub Codespaces][codespaces] は、ブラウザーでコードの作成、実行、デバッグができるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を利用できます。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、手動でサービスをすべてインストールする場合よりもずっと高速です。この間、次の演習で取り上げる GitHub Copilot のほかの機能を確認して構いません。

> [!CAUTION]
> 次の演習で codespace に戻ります。今は、ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは、codespace またはローカルの [dev container][dev-containers] 内で実行できるように構築されています。どちらにもスムーズな実行に必要な前提環境が揃っています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択します。VS Code が codespace と同じ dev container をビルドします。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

VS Code のエディターで GitHub Copilot Chat の agent mode を使用するには、GitHub Copilot Chat 拡張機能をインストールする必要があります。GitHub Codespace を使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension] からインストールできます。または、VS Code の **Extensions** ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能をインストールしたら、GitHub アカウントで認証する必要があります。

1. codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力し、Enter キーを押します。これで Copilot Chat が起動します。
4. 認証していない場合は、GitHub アカウントへのサインインを求められます。指示に従って認証します。

    ![Copilot Chat の認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ リポジトリのコピーを作成し、コードの作成を始める際に使用する codespace の作成を開始しました。

## 次のステップ

Copilot に取り組ませましょう。[演習 1 - カスタム指示][next-lesson] に進み、プロジェクトの規約を Copilot に学ばせます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/

---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode で絞り込み機能を作成しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを自分で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを提供する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーで絞り込み機能を手動テストさせます。
- ブランチを公開して、絞り込み作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エディターの外部にアクセスできるようになると、agent mode ははるかに強力になります。Copilot がそれを実現する仕組みが Model Context Protocol (MCP) です。エージェントが外部ツールやサービスに接触するための標準的な方法です。

![Agent mode の内部構造と、コンテキスト、LLM、MCP サーバーと VS Code 拡張機能が提供するツールとのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使用すると、AI エージェントはリアルタイムで外部ツールやサービスと通信できます。これにより、リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作を実行したりできます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しです。既存の API や NPM パッケージなどのローカルツールなど、外部ツールとの通信管理を担当します。各 MCP サーバーは、AI エージェントがアクセスできる異なるツールとリソース セットを表します。

よく使われる既存の MCP サーバーは次のとおりです。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API へのアクセスを提供します。リポジトリの作成、既存リポジトリの更新、issue とプルリクエストの管理などの操作を AI エージェントに実行させます。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使用したブラウザー自動化機能を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などの操作を AI エージェントに実行させます。

ほかにも、さまざまなツールやリソースへのアクセスを提供する MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティに関しては、MCP サーバーをプロジェクトのほかの依存関係と同じように扱ってください。MCP サーバーを使用する前に、ソースコードを慎重に確認し、公開者を検証し、セキュリティへの影響を考慮してください。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセス権限の付与には注意してください。

## MCP 構成を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用可能な MCP サーバーを構成します。

1. codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが構成されていることを確認します。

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

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot はバックログの issue を読み取ることができました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するため、ローカルへのインストールは不要です。VS Code が HTTP経由で接続し、Copilot がツールを初めて使用する際に GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が制御できるブラウザーを提供します。機能テストに必要なのはまさにこれです。

1. `.vscode/mcp.json` に、次のように `github` と並べて `playwright` エントリを追加します。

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

リモートの `github` サーバーとは異なり、`playwright` は**ローカル** サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して、ローカル マシン上で起動します。`--headless` フラグは、表示ウィンドウなしでブラウザーを実行するよう Playwright に指示します。これは、表示用デスクトップがない codespace 内で必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは、エンドツーエンド テストに Playwright をすでに使用しています。そのため、Playwright が必要とするブラウザーは通常すでにインストールされています。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行させてから再試行します。

## サーバーを開始して信頼する

VS Code は MCP サーバーを**必要に応じて**開始します。Copilot がサーバーのツールを初めて必要とした際に、サーバーを起動し、信頼するか確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上部に **Start** アクションが表示されます。選択してサーバーを起動し、構成が正しいことを確認します。
2. VS Code がサーバーを信頼するか確認を求めた場合、構成を確認し、サーバーの起動を許可する選択をします。

手動で開始することは任意です。開始を省略した場合は、次のステップで Copilot が初めてツールを必要とするときに、VS Code がサーバーを起動し、信頼を確認します。

## 絞り込み機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できる実ブラウザーを提供します。アプリを自分で操作して確認する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を説明します。会話から離れずに、機能が期待通りに動作することを確認できる最速の方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使用します。ボタン、リンク、リスト項目などの構造化されたラベル付き要素を、支援技術と同じ方法でエージェントが解釈します。そのため、簡単な機能チェックがアクセシビリティの簡易確認にもなります。

サーバーと app を接続したら、Copilot に作成したばかりの絞り込み機能の確認を依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各ステップを実行し、結果を報告します。issue の受け入れ基準と照らして要約を確認します。問題がある場合はフォローアップ 質問をするか、プルリクエストを作成する前に修正を依頼します。

> [!NOTE]
> このテストでは、app を `http://localhost:4321` で実行しておく必要があります。dev server を停止している場合は、プロンプトを送信する前に再起動します。Copilot が Playwright MCP サーバーを初めて使用するときにブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行させて再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたため、チームにレビューしてもらうためのプルリクエスト (PR) を作成します。最初のステップは、`filtering-vscode` ブランチを公開することです。

1. codespace の **Source Control** パネルに移動し、Copilot が加えた変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、プルリクエストを作成する方法は複数あります。すでに GitHub Copilot を使用しているため、Copilot に PR を作成させましょう。関連 issue を見つけ、issue に関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェント ドロップダウンで **Agent** を選択し、Copilot が GitHub tools を使用できるようにします。
3. Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報収集と操作を行えるようにします。GitHub tool を初めて使用する場合は、GitHub への認証を求められることがあります。指示に従って許可します。
5. Copilot が issue を検索し、正しい issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認します。まだ**マージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを提供する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーで絞り込み機能を公開前にテストしました。
- ブランチを公開し、絞り込み作業のプルリクエストを作成しました。

MCP サーバーを使って機能を**テスト**しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティ レビューなどの特定タスクを効率化する[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration

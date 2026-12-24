---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に苦しんでいる組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がないためバックログに残っている機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を生成します。これにより、面倒なタスクを任せられ、開発プロセスを加速し、開発者は全体像に集中できます。

Copilot cloud agent では、次のことを確認します。

- コード生成用の環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- スコープを明確にした issue の重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toysには、対処したい技術的負債があります。最初にサイトを作成した契約者はドキュメントを理想的な状態にしておらず、実際にはドキュメントがほとんどありません。最初のステップとして、アプリケーション内のすべての export function に TSDoc ドキュメント コメントを追加することを検討しています。

さらに、デザイン チームはゲームの発見体験を改善する準備ができています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを関連ゲームとして表示し、ユーザーがブラウズを続けられるようにしたいと考えています。洗練された実装ではなく、UX の受け入れテストに使えるものが必要です。これは現在ブロッカーですが、ほかの issue の優先度が高い状態です。

これらは、優先度が下がりがちなタスクであり、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent は非同期で作業するため、開発者はほかのタスクに集中し、完了後に Copilot の作業を確認して期待通りかを検証できます。

## GitHub Copilot cloud agent の紹介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。人間と作業する場合と同様に、複数の方法があります。[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)ことも可能です。割り当てられると、Copilot は進行状況を追跡するドラフト PR を作成し、環境をセットアップし、タスクの作業を開始します。作業中でも完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知します。

## スコープを明確にした instruction の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるものではありません。一見簡単な操作でも、詳細を確認すると複雑になることがあります。[Copilot cloud agent のタスクのスコープを意識][cloud-agent-best-practices]してください。AI ペア プログラマーとして扱い、段階的に作業し、学習し、試行し、必要に応じて適応します。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習でカスタム instruction と Copilot を案内する仕組みを確認しました。カスタム instruction を実際に使用したことがあれば、`.github/copilot-instructions.md` の動作を確認しています。そうでない場合は、ここで簡単に確認するよいタイミングです。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で確認し、後でその影響を見つけられるようにします。

リポジトリの GitHub Web UI または実行中の codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript規約と TSDoc ドキュメント コメントの期待事項を確認します。
- `.github/instructions/unit-tests.instructions.md` - `**/*.test.ts` ファイルに instruction をスコープする `applyTo` frontmatter に注目します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てると、生成される PR の TSDoc ドキュメント コメント、TypeScript規約、コメントヘッダーを確認します。これらは instruction file に由来します。後の演習で PR をレビューする際に改めて説明します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には、誰が関与するかにかかわらず、特定の環境とセットアップ スクリプトが必要になることが一般的です。適切な状態であることを確認するためにスクリプトを実行する必要があります。タスクを Copilot に割り当てる場合も同じです。Copilot は SWE と同じような方法でタスクを実行します。

cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。この環境をカスタマイズするには、作業開始前に実行する[専用セットアップ ワークフロー][setup-workflow]を作成します。設定ファイルは `.github/workflows/copilot-setup-steps.yml`です。必要な開発ツールと依存関係へのアクセスを提供できます。このラボではフローと学習機会を考慮して事前に構成されています。Node.js、プロジェクト依存関係、エンドツーエンド テスト用ブラウザー バイナリ、移行およびシード済みの単一 Astro app 用 SQLite データベースへ Copilot がアクセスできるようになります。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ ステップをテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各ステップ*に必要な最小権限を設定します。Copilot の操作には専用トークンが使用されます。
    permissions:
      # 依存関係のインストールなどのセットアップ ステップでリポジトリをクローンする場合は、`contents: read` 権限が必要です。セットアップ ステップでクローンしない場合は、ステップ完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app セットアップ - Node.js（app 全体は現在 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストで使用できるよう、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub workflow ファイルと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps`という単一ジョブを含みます。このジョブは、Copilot が PR の作業を開始する前に GitHub Actionsで実行されます。
- `workflow_dispatch` トリガーを使用すると、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、ワークフローが正常に実行されることを確認できます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、ほとんどのプロジェクトでは情報が古くなっているか、まったくありません。これは放置されがちな技術的負債であり、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。幸い、Copilot はドキュメント作成に優れており、Copilot cloud agent に割り当てるのに適した issueです。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com上のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。一覧に PR が表示されない場合は、しばらく待ってブラウザー ウィンドウを更新します。
12. 数分後、Copilot が todo リストを作成していることがわかります。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境（前述のワークフロー）を作成し、プロジェクトを分析し、問題への対処方法を決定しています。

13. リストと実行予定のタスクを確認します。
14. プルリクエストのタイムラインをスクロールすると、Copilot が issue の作業を開始したことを示す更新が表示されます。
15. **View session** ボタンを選択します。

  ![Copilot セッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されるまでウィンドウを更新する必要がある場合があります。

16. live session をスクロールして確認します。Copilot が問題をどのように解決するかを確認できます。コードを調査し、状態を理解し、計画を考えて決定し、コードを作成します。

この処理には数分かかる場合があります。Copilot cloud agent の主な目的の 1つは、タスクを非同期に実行し、ほかの作業に集中できるようにすることです。この機能を活用して、ほかのタスクを Copilot cloud agent に割り当てつつ、アプリケーションに機能を追加するコード作成に注目します。

## ゲーム詳細ページに関連ゲーム セクションを追加する

前述のとおり、GitHub Copilot cloud agent の利点は、ユーザーが 1つのタスクに集中している間に別のタスクを任せられることです。デザイン チーム向けに関連ゲーム セクションを追加する作業は時間がかからないかもしれませんが、その時間をほかのタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次のように設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

すぐに、issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![Copilot が作業中であることを示す eyes emoji](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が 2つ目の依頼に取り組んでいます。Copilot cloud agent は SWE と同様の方法で作業するため、常に監視する必要はありません。完了後にレビューします。次にカスタムエージェントの作成と使用に注目しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent を使うと、issue を Copilot に割り当て、非同期で作業させられます。技術的負債の解消、新機能の作成、コードのフレームワーク間移行支援に使用できます。

次の概念を確認しました。

- コード生成用の環境をカスタマイズしました。
- 操作を安全に実行する方法を確認しました。
- スコープを明確にした issue の重要性を確認しました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用に注目できます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム instructionも利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

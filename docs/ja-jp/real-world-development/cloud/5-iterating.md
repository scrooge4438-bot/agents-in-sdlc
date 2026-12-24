---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot と作業しました。コードにドキュメントを追加し、デザイン チームが反復できる関連ゲーム機能を作成し、ハイ コントラスト モードとライト モード切り替えを含むアクセシビリティ機能を実装しました。コード変更を確認し、必要に応じて Copilot にフィードバックして作業を改善します。

### シナリオ

繰り返し強調されているように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを進める必要があります。そのため、チーム全体のレビューを有効にする前に、GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するためのセキュリティ制約が設けられています。次の制約があります。

- Copilot はリポジトリへの読み取り権限と、コードに使用する**ブランチだけ**への書き込み権限を持ちます。
- cloud agent は GitHub Actions 内で実行され、作業用の一時的な環境を個別に作成します。
- GitHub Actions のワークフローは、実行前に人間の承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは既定で制限][agent-firewall]されます。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が生成した最初のプルリクエスト（コードへのドキュメント追加）を確認します。この作業は GitHub.com の標準 PR インターフェイスで行います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。これは**想定された動作**です。既定では外部リソースへのアクセスが制限され、外部 MCP サーバーへの呼び出しも含まれます。[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエスト一覧を開きます。
3. **Add missing documentation** またはそれに近いタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilot がまだタスクを実行中の場合、プルリクエストには **[WIP]** フラグがあります。その場合は、Copilot が作業を完了するまで待ちます。数分かかることがあります。

4. プルリクエストの準備ができたら、**Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc ドキュメント コメントやほかのドキュメントを含む更新コードを確認します。正確な変更はタスクによって異なります。

   変更を確認する際は、TSDoc ドキュメント コメント、TypeScript規約、コメントヘッダーを探します。これらは演習 2 の冒頭で確認したカスタム instruction file に由来します。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻りスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションにワークフローがキューに追加されます。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot と作業することは、一方向ではありません。チームメンバーにタグ付けするのと同じように、PR のコメントやコードのインライン コメントで Copilot にタグ付けできます。Copilot がコメントを検知し、新しいセッションを開始して対応します。結果は非確定的なので、依頼内容を固定的に示すことはできません。Copilot に更新を依頼する例は次のとおりです。

- 各コード ファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc ドキュメント コメントを追加する。
- Astro app の構造を説明する README を作成する。

1. 生成されたドキュメントの変更を依頼するコメントを追加し、ほかのユーザーと同じように **@copilot** をタグ付けします。上記の案を使うか、コードベースで見たいドキュメントに関する別の提案をします。
2. **View Session** を選択し、Copilot が作業を実行する様子を確認します。Copilot が更新用の新しいセッションを開始します。
3. **Back to pull request** を選択して PR に戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プルリクエストに新しいコミットが追加されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復できます。満足したら、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue を解決するために Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** またはそれに近いタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認して問題がなければ、**Conversation** タブに戻りスクロールします。
6. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
7. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

8. PR のチェック セクションにワークフローがキューに追加されます。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **省略可能:** Codespaceでこのブランチに切り替え、関連ゲーム機能を手動テストできます。Codespace に移動し、ターミナルで次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を作成しました。以前と同じように、Copilot cloud agent と反復的に作業して更新を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーと TSDoc ドキュメント コメントを追加するよう依頼できます（この issue はカスタム instruction の更新**前**に割り当てたことを覚えておいてください）。以前と同じように、**Conversation** タブに新しいコメントを追加すると Copilot が検知し、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティ エージェントを使って実装されたアクセシビリティ機能をレビューします。この PRには、演習 3で割り当てたハイ コントラスト モードと、演習 4で Mission controlから依頼したライト モードの両方が含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** またはそれに近いタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだタスクを実行中の場合、プルリクエストには **[WIP]** フラグがあります。作業が完了するまで数分待ちます。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モードを切り替えるトグル UI コンポーネント
   - ユーザー設定を永続化するためのローカルストレージ
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻りスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションにワークフローがキューに追加されます。問題がなければ、単一の Astro app のプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **省略可能:** Codespaceでこのブランチに切り替え、アクセシビリティ機能を手動テストできます。Codespace に移動し、ターミナルで次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードの切り替えをテストして、期待通りに動作し、ページ再読み込み後も保持されることを確認します。

カスタムアクセシビリティ エージェントが、アクセシビリティのベスト プラクティスに従って Copilot に機能を実装させるのに役立ったことに注目してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** をタグ付けして更新を依頼できます。

## 省略可能な演習 - 委任を続ける

cloud agent は、実際のバックログ項目を任せてほかの作業に集中できる場合に最適です。習慣を身につけるため、リポジトリに issue を追加し、Copilot に割り当てます。例は次のとおりです。

- ゲーム詳細ページに支援関心者向けフォームを作成する。
- ゲーム一覧にページネーションを実装する。
- データアクセス helperに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで、次のことを行いました。

- **このリポジトリに含まれるカスタム instruction fileを確認**し、cloud agent の出力にどのように影響するかを確認しました。
- **issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイ コントラスト モードとライト モード切り替えを追加しました。
- **Copilot agents ページを Mission controlとして使用**し、アクセシビリティ セッションを監視および方向付けました。
- **cloud agent のプルリクエストをレビューして反復**し、`@copilot` をタグ付けして変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスは、このハーネスで練習した内容を補完します。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDEから Copilot Chat agent mode と MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — ターミナルから 2つのレビュー済み変更を提供し、Plan モードと Autopilot モード、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent への省略可能な `/delegate` ブリッジを使用します。

自分のリポジトリで次のアイデアを試してください。

- リファクタリングまたはテスト カバレッジの issue を cloud agent に割り当てます。
- 別の領域用のカスタムエージェントを作成します。
- 別のスタック用に `copilot-setup-steps.yml` をセットアップします。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agentsについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの構成][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/

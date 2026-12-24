---
title: "演習 2 - Copilot Agent Modeで新しい機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、複数のファイルを更新したり、テストの実行などの操作が必要になることが一般的です。開発者のフローでは、必要なファイルをすべて探し、変更を加え、テストを実行し、デバッグし、見落としたファイルを特定し、さらに更新します。

ここで Copilot Agent Mode が役立ちます。

Copilot Agent Mode は、IDE 内でより自律的に動作します。開発者と同じように、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、発見した問題を自動修復します。Agent Mode を使ってサイトに新しい機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験向けに作られています。agent mode は IDE 内でタスクを実行し、短いフィードバック サイクルと対話を可能にします。cloud agent は issue とプルリクエストを通じてチーム メンバーのように非同期で作業するペア プログラマーとして設計されています。

この演習では、次の方法を学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して連携した変更を行う方法。
- GitHub Copilot Agent Mode が UI とデータ レイヤーにまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの数が増えるにつれて、ユーザーがカテゴリとパブリッシャーで絞り込めるようにします。前の演習ですでに publishers helper を追加しているため、Copilot Agent Mode を使って残りのデータ レイヤー、UI、テスト作業を完了します。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者向けテーマのボードゲーム クラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。このサイトは単一の Astro app で、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を通じて frontmatter 内からローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` に置かれ、対話機能は標準 DOM API を使用する小さくスコープされた Astro `<script>` で追加します。

### Web サイトを開始する

Web サイトを簡単に実行できるよう、単一の Astro dev server を起動する `npm run dev` タスクを用意しています。GitHub Codespace で次の手順を実行します。

1. codespace に戻ります。前の演習の後は `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナル ウィンドウを開きます。
3. 絞り込み作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを開始します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう求めるダイアログが表示された場合、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルで Astro server アドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace を使用している場合、Codespace ターミナルから localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは、Web サーバーをホストする codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトを実行したら、機能を確認できます。主な機能は次のとおりです。

- **ホーム ページ**: ボードゲームの一覧とタイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細情報を表示します。

## Copilot を使ってバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。

Web サイトの初期実装は機能していますが、新しい機能を追加して強化します。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、issue のバックログが自動的に作成されています。GitHub Copilot に一覧を表示させます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。**Agent** エージェントは、ファイルにまたがる変更を計画して実装し、ターミナル コマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため、instruction に含めています。得られるコードの提案は比較的一貫したものになることを期待していますが、LLM は確定的ではないため、ワークショップで示した内容と異なる提案が得られる場合があります。これは正常で想定された動作です。

> [!NOTE]
> LLM は確定的ではないため、Copilot は異なる MCP コマンドを使用する場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、issue のバックログについて確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue 一覧を確認します。

Copilot がユーザーに最も役立つものを基準に、issue に優先順位を付けたことを確認します。

## instruction ファイルを確認する

エージェントにコードを生成させる前に、Copilot に作業コンテキストを提供するための instruction ファイルを確認します。[ユーザー インターフェース (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを活用します。このファイルには、Web サイトへの機能追加の方法に関するコンテキストがあります。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加のアプローチに関する全体的なガイダンスを確認します。以下が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト、アクセシビリティの原則。
   - 各ファイル種別用の instruction ファイルへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> instruction ファイルからほかの instruction ファイルやプロジェクト内のファイルを参照できます。パスは instruction ファイルの場所からの相対パスです。これにより再利用、複雑な instruction の分割、例やテンプレートの提供が可能になります。

## 絞り込み機能を実装する

絞り込みを完成させるには、アプリケーションに少なくとも 3つの更新が必要です。

- データ レイヤー (`src/lib/`) の残りの絞り込みロジックを追加または改善する
- 絞り込み動作のテストを追加または更新する
- ゲーム一覧ページを更新して絞り込み UI を導入する

さらに、コードベースにマージする前にすべてのテストを実行し、成功させる必要があります。Copilot Agent Mode はこれらのタスクを実行できます。機能を追加しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択し、instruction ファイルとして指定します。

   ![UI instruction ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで、引き続き **Agent** を選択します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして引き続き **Claude Sonnet 4.5** を選択します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、目的の機能に関連するファイルを特定する様子を確認します。データ レイヤーの helper、UI、テストが見つかります。その後、ファイルを変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調査している様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は、プロジェクトの調査、ファイルの変更、テストの実行など、複数のタスクを実行します。タスクとコードベースの複雑さによっては数分かかる場合があります。その間、コード エディターに **Keep** ボタンと **Undo** ボタンが表示される場合があります。Copilot の作業が完了すると、すべての変更について **Keep** または **Undo** を選択できるため、作業中に選択する必要はありません。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テストの実行を確認する Copilot Chat ペインのダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、一部のテストが失敗したりすることがあります。それでも問題ありません。Copilot はコード生成とテストを行き来し、タスクを完了してエラーが検出されなくなるまで作業します。

   ![Copilot Agent Mode の完了した Chat セッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、常にレビューすることが重要です。

10. 実行中の Web サイトのブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに新しい機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode は、UI とデータ レイヤーにまたがる新機能を実装できます。
- Copilot Agent Mode はプロジェクトを調査し、関連ファイルを特定して連携した変更を行えます。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューできます。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの数が増えると、ページネーションが必要になります。この演習で学んだスキルを使って、Copilot にページネーションを実装するよう依頼します。考慮事項は次のとおりです。

- 既存の instruction ファイルを含む、既存のベスト プラクティスに従います。
- ページサイズをユーザーが選択できるようにするか固定するかなど、ページネーションの実装方法を検討します。
- プロンプトを作成する際は、望ましい実装を得られるよう Copilot に必要なガイダンスを提供します。
- GitHub Copilot と反復的に作業し、変更を依頼してコンテキストを提供する必要があります。これは Copilot と作業する通常のフローです。

## リソース

- [Copilot ask、edit、agent mode: 内容と使用場面][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

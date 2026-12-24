---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルとしてエージェントを定義することで、特定の作業をより効果的に実行できるよう、集中した instruction、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に提供できます。チームは専門知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] 準拠を強制するアクセシビリティ エージェント、安全なコーディング手法に従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、instruction を定義する Markdown プロンプトがあります。

### カスタムエージェントと agent skill の違い

カスタムエージェントと[agent skill][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を伝えます。分け方として、**カスタムエージェント**は作業者、**skill**はツールと考えると分かりやすいです。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、作業の一環として skill（さらにはほかのエージェント）をオーケストレーションするよう設計されています。このラボでは、アクセシビリティ カスタムエージェントがアクセシビリティ ガイドラインに照らしてサイトをレビューし更新します。その作業で、プルリクエスト ワークフロー skill やテストの実行と管理を行う skill を呼び出せます。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AI を扱う場合と同じく、テストと反復を通じて環境とシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近のユーザー フィードバックでは、テキストと背景のコントラスト不足により、現在のダーク テーマを読みづらいと感じるユーザーがいることが示されました。このアクセシビリティ上の懸念に対処するため、デザイン チームはオンとオフを切り替えられるハイ コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装したいと考えています。カスタムエージェントを使用して機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタムエージェントをレビューします。
- Copilot Chat のアクセシビリティ エージェントを使ってハイ コントラスト モードを実装します。

## アクセシビリティ カスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容をレビューし、Copilot をどのように案内するかを確認します。

codespace に戻り、ターミナルを開いて、アクセシビリティ作業用の `main` から新しいブランチに切り替えます（演習 3 の絞り込み PR は別のままにします）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 続いて、次の内容を強調するセクションを確認します。
   - アクセシブルな Web サイトのコードを生成する際の主要な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と問題点の一覧。

## Copilot Chat でカスタムエージェントを使用する

VS Code には、`.github/agents` に定義されたすべてのカスタムエージェントが Copilot Chat ビュー下部のエージェント ドロップダウンに表示されます。カスタムエージェントを選択すると、そのエージェントの instruction とツールにチャット セッションをスコープできます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。

1. エージェント ドロップダウンで **Agent** を選択します（まだ選択されていない場合）。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャット ビュー下部のエージェント ドロップダウンを選択します（現在のエージェントが表示され、既定では **default** です）。
3. 使用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティ エージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始します。コードベースを調べ、変更を提案し、プロジェクト ファイルを編集します。各編集はファイル パスとレビューできる差分とともにチャット内にインラインで表示されます。
6. 編集が適用されると、**Files changed** インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。作業中に Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

この進行中の作業は次の演習でレビューおよび方向付けします。

## まとめと次のステップ

このレッスンでは、特定のタスクと領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と標準を再利用可能なエージェントにまとめられます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat agent mode でカスタムエージェントを使用する方法。

次は、エージェントの作業を[監視して案内][next-lesson]します。変更を確認しながら進行中のセッションにライト モード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents

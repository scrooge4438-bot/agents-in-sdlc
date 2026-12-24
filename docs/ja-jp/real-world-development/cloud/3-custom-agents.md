---
title: "演習 3 - カスタムエージェント"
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

カスタムエージェントでは、次のことを確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て。

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるよう取り組んでいます。最近のユーザー フィードバックでは、テキストと背景のコントラスト不足により、現在のダーク テーマを読みづらいと感じるユーザーがいることが示されました。このアクセシビリティ上の懸念に対処するため、デザイン チームはオンとオフを切り替えられるハイ コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装したいと考えています。カスタムエージェントを使用して機能を生成します。

## アクセシビリティ カスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容をレビューし、Copilot をどのように案内するかを確認します。

codespace に戻り、アクセシビリティ カスタムエージェント ファイルをレビューします。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 続いて、次の内容を強調するセクションを確認します。
   - アクセシブルな Web サイトのコードを生成する際の主要な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と問題点の一覧。

## issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作するための中央の場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、作業を方向付けたり追加のガイダンスを提供したりできます。まず、ハイ コントラスト モードを作成するタスクを Copilot に割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して新しい issue を作成します。
5. **Title** に `Add high contrast mode to website` と設定します。
6. **Description** に次を設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![Custom agent と Accessibility が強調表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の[カスタムエージェント][custom-agents]について確認しました。カスタムエージェントは、特定のタスクや領域に合わせた専門 AI アシスタントです。チームの専門知識と標準を再利用可能なエージェントにまとめることで、Copilot が特定の作業をより効果的に実行できるようにできます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て。

Copilot がハイ コントラスト モードを実装している間、Mission control から[エージェント セッションの監視と方向付け][next-lesson]に注目を移します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用するための準備][org-custom-agents]
- [企業でカスタムエージェントを使用するための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

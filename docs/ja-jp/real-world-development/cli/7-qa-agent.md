---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーから絞り込み機能を確認しました。次は、これらの機能を一貫した QA プロセスを持つ custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用できる quality assurance profile を作成して確認します。
- QA agent を選択し、絞り込みの issue と照らし合わせて結果をレビューします。

## シナリオ

Tailspin Toys では、プル リクエスト (PR) を開く前に、要件、コード品質、自動チェック、テスト範囲、ブラウザーでの動作を一貫して確認したいと考えています。custom agent を使うと、QA の手順を調整し、再利用できるレポートを作成できます。

## custom agent とは

custom agent は、Markdown profile で定義する専門化された Copilot です。profile には、agent の目的、instruction、使用できる tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を示し、`quality-checks` skill は繰り返し実行できるチェックをまとめ、Playwright MCP はブラウザー操作の tool を提供します。QA profile は、それらの機能を使って要件を評価し、結果を報告する方法を Copilot に伝えます。既存の機能を置き換えたり、別の会話を始めたりするものではありません。

## QA profile を作成する

機能の PR を開く前に、再利用できる QA profile を Copilot に作成してもらいます。実行するチェックと、守るべき境界の両方を profile に記載します。

1. Codespace に戻り、絞り込みの会話が Interactive モードであることを確認します。
2. default agent に次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## profile を確認する

作成した agent を使う前に、Copilot が想定した QA の流れと制約を profile に反映したことを確認します。これにより、検証だけを依頼したのに不完全な agent や範囲の広すぎる agent が機能を変更するのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、含めると agent の表示名が明確になります。
3. profile の指示を読み、QA が要件を起点とし、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードを変更する前に確認を求め、変更を commit したり PR を開いたりしないことを確認します。
5. 必要な役割や制約が欠けていたら、続行する前に default agent に修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトの agent を読み込みます。profile を作成したら同じ絞り込みの会話を再開し、QA を選択します。そうすると、すでに会話に含まれている issue と計画の決定事項を使えます。

1. 次の prompt を使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりの agent は、使用可能な agent の一覧に表示されない場合があります。その場合も、上記のコマンドで有効にできます。

2. 次の prompt で、機能をレビューするよう QA agent に依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業する様子を確認します。
4. 作業が終わったら、レポートを読みます。

## まとめと次のステップ

再利用できる専門的な役割を追加し、その作業をレビューしました。このレッスンでは、custom agent が instruction、skill、MCP tool と連携する仕組みを確認し、QA profile を作成して、選択した agent で issue の要件を検証しました。

実装、skill の更新、QA profile、テスト、検証レポートを確認できました。次は、[機能の PR を作成し、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI の custom agent を作成する][create-agents]
- [custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration

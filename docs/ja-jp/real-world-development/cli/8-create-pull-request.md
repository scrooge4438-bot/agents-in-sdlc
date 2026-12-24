---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "絞り込み、instruction、skill の更新、QA profile、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

絞り込みの実装、instruction の更新、skill の更新、quality assurance (QA) profile、テストが、1 つのブランチに保存されています。これらをまとめてレビューし、プル リクエストを開きます。星評価のプル リクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent を複数の PR に分けます。このワークショップでは、流れを簡略化するため、絞り込みと品質向上の作業を 1 つの会話とブランチで進め、1 つの PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージまでの作業を自動化する方法を確認します。
- 機能全体の変更と検証結果を調べます。
- 絞り込みの PR を作成します。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

絞り込み機能の作業を通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys では、マージの許可を開発者が管理しながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プル リクエストをマージ可能な状態にするための残りの作業を自動化します。有効にすると、Copilot は PR を妨げている内容に取り組みます。たとえば、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要な場合の rebase を行い、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

ここまでは、自分で **Merge pull request** を選択してきました。Agent Merge にその処理を任せることもできます。Agent Merge を有効にする前に、作業をレビューし、マージしてよいことを確認してください。

## Agent Merge で PR を管理する

コードを作成したら、まとめてレビューし、PR を作成して、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功すると、マージを実行します。
7. Copilot が「PR #14 was squash-merged successfully.」のようなメッセージを表示したことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限の不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されていれば、レビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コード生成、テストと検証、プル リクエストの処理など、開発プロセスの一部を自動化しました。このレッスンでは、Agent Merge の仕組みを確認し、機能全体の変更と検証結果をレビューして、PR を作成しました。その後、Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、cloud agent への任意の委任に使える[便利な Copilot CLI slash command を確認します][next-lesson]。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

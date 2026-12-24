---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の作業を進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されている絞り込みの issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- 絞り込みの issue から始め、Plan モードで方針を決め、Autopilot モードで構築し、Interactive モードでレビューしました。
- custom instruction でエージェントに指示し、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーで絞り込みを確認しました。
- quality assurance (QA) custom agent を作成して選択し、要件、テスト範囲、skill の結果、ブラウザーでの根拠を評価しました。
- 絞り込みの変更全体をレビューし、Agent Merge による PR の処理を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使う slash command を確認しました。

## 作成したもの

このワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価状態の表示をゲーム カードに追加します。
2. **絞り込みと品質向上のワークフロー:** 絞り込みを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA profile と関連テストを追加します。

絞り込みの計画から PR の作成までは、同じ会話とブランチを使いました。作業を簡略化するため、これらの内容を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を通じた Copilot のブラウザー操作でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告しました。QA は、その結果に要件とテスト範囲のレビューを加え、PR を作成する前の確認をまとめました。

追加するテストは、実際に不足している範囲を補うものである必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前にコードと根拠をレビューし、変更後は関連する根拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストと tool が、作業結果を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。こうしたカスタマイズは複数の会話で再利用し、チームのニーズに合わせて調整できます。instruction は標準を示し、skill は繰り返し実行するタスクを説明し、custom agent は専門の役割を定め、MCP server は外部 tool に接続します。エージェントの要約だけでなく、実際の変更と tool の結果をレビューしてください。

タスクに合った**モードとモデル**を選びます。**Plan** は実装前に方針を考えるとき、**Interactive** は範囲を絞った変更に取り組みながら確認を続けるとき、**Autopilot** は範囲を明確にしたタスクを任せるときに使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

ツールと同様に、コンテキストも重要です。何を作るか、なぜ必要か、どのように作るかを明確に伝えると、結果が大きく変わります。

## さらに試す

中心となるワークフローは完了しました。Copilot CLI には、さらに便利な機能があります。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別の作業を分離します。
- `/delegate` でタスクを Copilot cloud agent に送ります。

## 次のステップ

ツールを上達させるには、使い続けるのが一番です。本番コード、趣味のコード、いつか作ろうと思っていた小さなアプリなどで活用してください。チームと学んだことを共有し、お互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境で学ぶ場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

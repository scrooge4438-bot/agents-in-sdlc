---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの数演習では、ユーザー エクスペリエンスの改善と機能追加に関する 3つのタスクを Copilot cloud agent に任せました。cloud agent は非同期かつ自律的に動作しますが、これらのタスクを監視できることも重要です。

GitHub.com の[Agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールは複数あります。この Mission control では、プルリクエスト (PR) が開いているすべてのエージェント タスクを確認できます。実行された操作を確認し、進行中のセッションを方向付けることもできます。

このレッスンでは、次のことを行います。

- Agents ページで cloud agent のタスクを監視します。
- 進行中のセッションを方向付けし、機能を追加します。

## シナリオ

ハイ コントラスト モードを作成するようエージェントに割り当てた後、チームはライト モードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の追加をすでに進めているため、この機能を含めるのが自然だと考えました。エージェントの作業を方向付け、ハイ コントラストだけでなくライト モードも追加してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てられているすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。Copilot に割り当てた次のタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更する API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1つ選択します。Copilot が実行したタスクを確認します。次の操作が含まれる場合があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するための各ステップを実行する。

> [!NOTE]
> 表示されるステップは、Copilot の作業状態と採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインにも注目します。追加の監視として、PR と変更されたファイルを確認できます。

## cloud agent を方向付ける

アクティブなタスクを確認したので、ハイ コントラスト モードを作成中の Copilot にライト モード切り替えを含めるよう依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。正確なタイトルは、Copilot が使用した名前と現在の作業状態によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことを示すまで数分間セッションを監視します。次のようなメッセージが表示されれば開始されています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページの cloud agent タスクで、Steer active session while Copilot is working ダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> キーを押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、それを作業フローに取り込むことを確認します。

## Copilot に作業を任せる

以前と同じように、Copilot が更新されたタスクに取り組みます。メッセージ送信時に実行中だったステップが完了した後、新しい依頼を作業フローに組み込みます。

以前と同様に数分かかるため、ここまで学んできたことを振り返るよいタイミングです。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視および案内するための中心的なハブである Copilot agents ページを確認しました。この Mission control を使うと、アクティブなタスクと完了したタスクを追跡し、実行中の作業を確認し、進行中のタスクを方向転換してスコープを調整したり追加のガイダンスを提供したりできます。

次の概念を確認しました。

- Mission control と Agents ページで cloud agent のタスクを監視しました。
- 進行中のセッションを方向付け、機能を追加しました。

Copilot がアクセシビリティ機能の作業を完了したら、作成されたプルリクエストの[反復と改善][next-lesson]に注目を移します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

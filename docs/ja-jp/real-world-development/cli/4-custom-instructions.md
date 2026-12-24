---
title: "レッスン 4 - カスタム命令で Copilot に指示する"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、絞り込みのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定のやり方でタスクを進める必要があるなら、そのガイダンスを Copilot が参照できるようにします。[instruction file][instruction-files] では、求めるコードだけでなく、コードをどのように構成するかも説明できます。絞り込み機能を作成したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction と、パスに応じて適用される instruction file がエージェントにどう渡されるかを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の export 関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。`db` を注入可能な引数として受け取る場合は、その引数も記載します。
- 再利用可能な Astro component では `Props` の契約を説明し、関連するコードの変更時にはコメントを最新の状態に保ちます。
- 既存の書式設定と lint のガイダンスを維持します。

instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に渡します。

## Instruction file

custom instruction を使うと、コンテキストや設定を Copilot に渡して、コーディング スタイルや要件を理解させられます。コーディング規約、ライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体に適用する instruction も、特定のファイル種別に適用する instruction も作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別に適用されます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式の instruction file も[サポートしています][custom-instructions-support]。

### このプロジェクトの custom instruction file を確認する

スターター プロジェクトには、instruction file がいくつか含まれています。変更を加える前に、既存のファイルを確認して影響を比べます。

1. Codespace に戻ります。
2. Codespaces のエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro、Drizzle データ レイヤー、テストなどの instruction を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob によって、instruction を適用するファイルが決まります。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内のファイルへのリンクを確認します。大きな instruction を小さく再利用しやすい単位に分け、Copilot が参考にできる例を示せます。

### instruction file を更新する

このプロジェクトには、TypeScript に TSDoc comment を追加する標準がまだありません。`.github/copilot-instructions.md` を更新し、絞り込みの会話を再開してから Copilot に変更を適用してもらいます。

1. 絞り込みの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチからリポジトリの root で保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   必要に応じて、絞り込みの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. `.github/copilot-instructions.md` を開きます。
4. 35 行目付近にある **Code formatting guidance** セクションを探し、最後に次の項目を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

5. ファイルを保存します。
6. Copilot CLI で保存した絞り込みの会話を再開し、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

7. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc comment がコードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot CLI が instruction file をどう読み取るかを確認し、新しい標準を追加して、コードへの影響を確認しました。具体的には、次のことを行いました。

- リポジトリの instruction と、パスに応じた instruction file を確認しました。
- instruction file を更新し、コーディング標準を追加しました。
- 更新されたガイダンスを絞り込み機能のコードに適用しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行します][next-lesson]。

## リソース

- [GitHub Copilot CLI に custom instruction を追加する][instruction-files]
- [custom instruction のサポート][custom-instructions-support]
- [効果的な custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

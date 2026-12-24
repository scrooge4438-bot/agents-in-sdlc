---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知ってほしい背景情報がある場合は、そのコンテキストを参照できるようにする必要があります。Copilot と特定のコンテキストを共有する方法は複数あり、その中でも重要なのが[指示ファイル][instruction-files]です。指示ファイルはコード生成に関するガイダンスを提供します。

この演習では、次のことを行います。

- リポジトリ カスタム指示とパス スコープの指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- 現在の指示を使用して、絞り込みの最初のデータ スライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、新しい標準を生成コードが採用する様子を確認します。
- 指示の更新と絞り込みスライスを `main` にコミットし、次の演習で更新されたガイダンスを Copilot が使用できるようにします。

> [!CAUTION]
> 生成コードが設定した標準の一部から逸脱することがあります。Copilot の出動結果は確定的ではありません。この演習の目的は、指示を更新した後の動作の変化の傾向を確認することで、文字単位で出力を一致させることではありません。

## 指示ファイル

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys の例は次のとおりです。

- データ レイヤーには常にユニット テストが必要です。
- UI はダーク モードでモダンなデザインにします。
- TSDoc ドキュメント コメントとしてコードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルが行う処理を説明するコメント ブロックを追加します。

指示ファイルを使用することで、強調したプラクティスに沿ってタスクを実行できる正しい情報を Copilot に渡します。

### カスタム指示

カスタム指示を使用すると、コンテキストと設定を Copilot に渡し、コーディング スタイルと要件を理解させられます。この強力な機能は、より関連性の高い提案やコード スニペットを得るために Copilot を誘導できます。好みのコーディング規約、ライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体や特定のファイル種別に対する指示を作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の指示ファイルです。このファイルには、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。使用する技術スタック、構築中の内容の概要、ベスト プラクティス、グローバル ガイダンスなどです。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別に作成できます。TypeScript や Astro などの特定の言語や、UI コンポーネントの作成、新しいユニット テスト セットの作成などのタスクに関するガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使用され、コード補完や next-edit suggestions には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と、`applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使用した指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイル管理のベスト プラクティス

指示ファイルの作成に関する詳細な説明はワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的なアプローチです。大まかには次のとおりです。

- `copilot-instructions.md` の指示は、構築中の内容の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスに限定します。
- `*.instructions.md` ファイルは、ファイル種別（ユニット テスト、Astro コンポーネント、データ レイヤー）や特定のタスクに関する具体的な指示を提供します。
- 自然言語を使用します。ガイダンスを明確にします。コードがどのような場合に適切または不適切かの例を示します。

指示ファイルには唯一の正解がありません。AI を使用する唯一の正解もありません。試行錯誤を通じて、自分のプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、堅牢な指示ファイル群があることが望ましいです。このプロジェクトの指示ファイルには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用のファイルがあります。
>
> Copilot に指示ファイルを生成させることもできます。各インターフェースで操作方法は異なります（たとえば、VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。関連する場所でこのレッスンが案内します。
>
> テンプレートや開始点を探していますか。[awesome-copilot][awesome-copilot]には、instruction file、カスタムエージェント、その他のリソースが集められています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを読みます。コアの `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UIで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** では、ネストされた **GitHub Actions Workflows** のガイダンスに注目します。これは Copilot と行うすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目します。リポジトリ root からの相対 glob を設定し、どのファイルに指示を適用するかを決定します。ここでは、`**/*.test.ts` に一致する TypeScript テストファイルすべてが対象になります。
5. このプロジェクトのユニット テスト作成に固有の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。ほかの指示ファイル（`unit-tests.instructions.md`など）や、プロジェクト内の既存ファイルへのリンクに注目します。これにより、大きな指示セットを小さく再利用可能なファイルに分割し、コード生成時に Copilot が参照する例を示せます（パスはリポジトリ rootではなく、指示ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須になっていません。次の手順で、TSDoc ドキュメント コメントとファイルコメント ヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習の codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。

カスタム指示の影響を確認するため、まず現在の instruction を使用してプロンプトを送信します。その後、instruction を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習のエディター タブをすべて閉じ、Copilot が必要なコンテキストだけを参照する状態にします。
2. `src/lib/publishers.ts` を開き、helper を配置する場所を Copilot に知らせます。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選択し、Copilot にファイル変更を適用させます。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、helper ファイルとテストなどにまたがるコード更新を適用します。
6. 提案された helper が、`db` クライアントを最初の引数として受け取り、型付きの publisher 配列を返す型付き関数であることを確認します。これは `.github/instructions/drizzle.instructions.md`（`src/lib/*.ts` に適用）のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc ドキュメント コメントとファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確定的ではないため、指示がなくても doc コメントが追加される場合があります。その場合でも問題ありません。目的は、instruction を更新した後の一貫性の向上です。

## 新しいリポジトリ標準を追加する

前述のように、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供するためのものです。リポジトリのコーディング標準を文書化して、コードの提案を改善します。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。約 27 行目にあります。このセクションにプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールがないため、生成された helper に doc コメントがありません。
3. 既存の標準の直下に次の Markdown 行を追加し、Copilot にファイルコメントヘッダーと TSDoc ドキュメント コメントを追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` または特定の言語、ファイル種別、タスク用の `*.instructions.md` ファイルを作成できます。リポジトリ レベルのファイルは、今回追加した doc コメントルールなど、プロジェクト全体の標準に適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が正しいファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルが次のようなコメント ブロックで始まることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準に従わせ、次の演習で使用する実際のコードに適用できました。

## instruction をコミットしてブランチをプッシュする

instruction ファイルはリポジトリのほかのアセットと同じように管理されるため、ソース管理の通常の手順を使用します。ブランチをコミットしてリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナル ウィンドウを開きます。
2. ターミナルで次を実行し、instruction の更新と helper の変更が存在することを確認します。

   ```bash
   git status
   ```

3. instruction の更新と、helper の土台を構築するため Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポート更新（テストなど）が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準 issue に関連付けてプルリクエストを作成します。手動でも作成できますが、プロジェクトに接続済みの GitHub tools を使用して Copilot に代行させます。

> [!NOTE]
> この演習は、Copilot が GitHub で初めて操作する演習です。プロジェクト テンプレートでは GitHub tools がワークスペースに接続済みです。初回の使用時に GitHub へのサインインが求められる場合があります。指示に従って許可してください。この接続がどのように機能するかは、後の演習（Model Context Protocol）で学びます。

1. codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント ピッカーで **Agent** を選択します。
3. instruction ファイルの更新に関する issue を見つけ、現在のブランチから PR を作成します。instruction の更新と、今後の絞り込み作業用に publishers helper の土台を追加したことを説明するよう依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue の検索と PR の作成を開始します。
5. Copilot に GitHub 操作をユーザーに代わって実行するよう求められたら、コマンドを確認して **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って PR をマージし、現在のブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェル コマンドの実行を許可するプロンプトが表示されたら、確認して **Allow** を選択します。

GitHub Copilot の支援を受けて、プルリクエストを作成しマージしました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使用して次を行いました。

- コード生成プロンプトを送信し、**既存**の instruction を使用した場合の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案コードが新しい標準を採用する様子を確認しました。
- instruction の更新と helper の土台を `main` にコミットし、次の演習で利用できるようにしました。

次は、[agent mode][next-lesson]でこれらの instruction を活用し、Copilot がコードベース全体に新しい機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction ファイル][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム instruction を改善する 5つのヒント][copilot-instructions-five-tips]
- [個人用カスタム instruction][personal-instructions]
- [Awesome Copilot - instruction ファイルやほかのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知ってほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[instruction file][instruction-files]は、Copilot に求めるものだけでなく、どのように実行してほしいかも伝える方法です。

この演習では、次のことを行います。

- リポジトリ カスタム指示とパス スコープの instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code および CLI ハーネスと異なり、ここでは*前後比較*プロンプトを実行しません。Copilot cloud agent は GitHub issue 上で非同期に動作するため、リアルタイムで比較しづらいからです。後の演習で cloud agent が生成したプルリクエストをレビューした際に、instruction file の影響を確認します。

## instruction file

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys の例は次のとおりです。

- データ レイヤーには常にユニット テストが必要です。
- UI はダーク モードでモダンなデザインにします。
- TSDoc ドキュメント コメントとしてコードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルが行う処理を説明するコメント ブロックを追加します。

instruction file を使用することで、強調したプラクティスに沿ってタスクを実行できる正しい情報を Copilot に渡します。

### カスタム指示

カスタム指示を使用すると、コンテキストと設定を Copilot に渡し、コーディング スタイルと要件を理解させられます。好みのコーディング規約、ライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体や特定のファイル種別に対する指示を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別に作成できます。TypeScript や Astro などの特定の言語や、UI コンポーネントの作成、新しいユニット テスト セットの作成などのタスクに関するガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使用され、コード補完や next-edit suggestions には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と、`applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使用した instruction file][custom-instructions-support]もサポートしています。

### instruction file 管理のベスト プラクティス

instruction file の作成に関する詳細な説明はワークショップの範囲外です。サンプル プロジェクトの例は代表的なアプローチです。大まかには次のとおりです。

- `copilot-instructions.md` の指示は、構築中の内容の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクト レベルのガイダンスに限定します。
- `*.instructions.md` ファイルは、ファイル種別（ユニット テスト、Astro コンポーネント、データ レイヤー）や特定のタスクに関する具体的な指示を提供します。
- 自然言語を使用します。ガイダンスを明確にします。コードがどのような場合に適切または不適切かの例を示します。

instruction file に唯一の正解があるわけではなく、AI を使う唯一の正解もありません。試行錯誤を通じて、自分のプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、堅牢な instruction file 群があることが望ましいです。このプロジェクトの instruction file には、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用のファイルがあります。
>
> Copilot に instruction file を生成させることもできます。各インターフェースで操作方法は異なります（たとえば、VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。
>
> テンプレートや開始点を探していますか。[awesome-copilot][awesome-copilot]には、instruction file、カスタムエージェント、その他のリソースが集められています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに含まれる instruction file を読みます。コアの `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UIで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** では、ネストされた **GitHub Actions Workflows** のガイダンスに注目します。これは Copilot と行うすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instructionがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目します。リポジトリ root からの相対 glob を設定し、どのファイルに instruction を適用するかを決定します。ここでは、`**/*.test.ts` に一致する TypeScript テストファイルすべてが対象になります。
5. このプロジェクトのユニット テスト作成に固有の instructionを確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。ほかの instruction file（`unit-tests.instructions.md`など）や、プロジェクト内の既存ファイルへのリンクに注目します。これにより、大きな instruction セットを小さく再利用可能なファイルに分割し、コード生成時に Copilot が参照する例を示せます（パスはリポジトリ rootではなく、instruction fileからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須になっていません。次の手順で、TSDoc ドキュメント コメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

次に行うのは、ドキュメントをコード内に TSDoc ドキュメント コメントとファイル レベルのコメントヘッダーとして残すよう、プロジェクト全体のルールを 1つ追加することです。後の演習で割り当てる issue に対して cloud agent が作業を始める際、このルールを使用します。

編集前に作業用ブランチを準備します（cloud agent は issue の対象ブランチから instructionを読みますが、編集は明確にコミットします）。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## instruction の更新をコミット、プッシュ、マージする

cloud agent は issue の対象ブランチから instruction fileを読みます。次の演習で issue を Copilot に割り当てると、Copilot は `main`からブランチを作成します。そのため、cloud agent が認識できるように instruction の変更を `main`に反映させる必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで `custom-instructions-cloud`から`main`へのプルリクエストを作成してマージします。これで cloud agent が次の演習で割り当てられた issue を処理する際に、これらの instructionを参照できます。

> [!TIP]
> このワークショップでは `main`で直接作業する場合は、ブランチを省略して `main`に直接コミットできます。ブランチの手順は、実際のプロジェクトで行う処理に合わせるためです。

## まとめと次のステップ

このプロジェクトで Copilot が instruction fileからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加しました。このワークショップの残りの演習で cloud agent が生成するプルリクエストに、追加した標準が反映されることを確認します。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム instruction を改善する 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - instruction fileなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

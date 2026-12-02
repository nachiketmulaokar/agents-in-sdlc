---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に「何を」実行するかだけでなく、「どのように」実行するかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスで対象を限定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、この演習では、指示を更新する前後に同じプロンプトを比較しません。Copilot cloud agent は GitHub Issue で非同期に作業するため、リアルタイムに並べて効果を示すことが難しいためです。この環境で後から cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- TSDoc のドキュメント コメントを使ってコードにドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コンテキストや好みを Copilot に伝え、コーディングスタイルや要件をより適切に理解させられます。好みのコーディング規約、ライブラリ、コメントの書き方などを指定して、より関連性の高い提案やコードを得ることができます。リポジトリ全体に適用する指示も、特定のファイル種類に限定した指示も作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに関するすべての依頼で Copilot に送られる単一の指示ファイルです。Copilot に送る多くのチャットや CLI の依頼に関係する、プロジェクト全体の情報を記載します。たとえば、技術スタック、開発対象の概要、ベスト プラクティス、全体的なガイダンスなどです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの作成などに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルを作成するすべての手順を説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次のようにします。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクト全体のガイダンスを記載します。
- `*.instructions.md` は、ファイルの種類 (ユニットテスト、Astro コンポーネント、データレイヤー) や特定のタスクに関する指示に使います。
- 自然な言葉を使い、分かりやすいガイダンスを記載します。コードのよい例と避けるべき例も示します。

指示ファイルの作成方法や AI の使い方に唯一の正解はありません。プロジェクトに合う方法は、試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意することをお勧めします。このプロジェクトの指示ファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルが含まれています。
>
> Copilot に指示ファイルを作成させることもできます。環境によって方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init`)。このワークショップでは、該当する箇所で各環境の方法を説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot] には、指示ファイル、カスタムエージェント、その他のリソースが多数含まれています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認します。コアとなる `copilot-instructions.md` が 1 つあり、さまざまなタスク用の `*.instructions.md` ファイルも用意されています。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針もあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象をリポジトリ ルートからの相対パスで決める glob であることを確認します。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象になります。
5. このプロジェクトでユニットテストを作成するときの指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの別の指示ファイルや、既存プロジェクト ファイルへのリンクを確認します。指示を再利用可能な小さなファイルに分け、Copilot がコードを生成するときに参考にする例を示せます (ここでのパスはリポジトリのルートではなく、指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順では、TSDoc のドキュメント コメントとファイル コメント ヘッダーのルールを追加します。

## リポジトリ全体の標準を追加する

ここで編集するのは、プロジェクト全体に適用するルールを 1 つ追加する作業だけです。コード内のドキュメントは TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーで記述するようにします。次の演習で Issue を割り当てると、cloud agent はこの指示を参照します。

編集の前に、作業用のブランチを用意します。cloud agent は Issue が対象とするブランチの指示を読みますが、ここでは変更をきちんとコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるためのファイルです。コードの提案を改善するため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。既存のコーディング標準は記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc のドキュメント コメントを追加するよう Copilot に伝えます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に置いて全体に適用することも、特定の言語、ファイルの種類、タスク用の `*.instructions.md` として作成することもできます。ここで追加したドキュメント コメントのルールのように、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

Cloud agent は、Issue が対象とするブランチの指示ファイルを読み込みます。次の演習で Copilot に Issue を割り当てるとき、cloud agent は `main` からブランチを作成します。そのため、cloud agent が新しい指示を参照できるように、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で Issue を割り当てると、cloud agent はこれらの指示を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチ作成を省略して `main` に直接コミットできます。ここでは実際のプロジェクトで使う手順を体験できるようにブランチを作成します。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルを参照する仕組みを確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。この環境の残りの演習で cloud agent が作成するプルリクエストをレビューするときに、標準が適用されていることを確認できます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルやその他リソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

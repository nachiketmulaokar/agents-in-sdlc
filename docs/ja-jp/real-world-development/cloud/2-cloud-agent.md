---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せて開発プロセスを速め、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成の環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。サイトの最初のバージョンを作った契約者が、ドキュメントを十分に作成しませんでした。実際、ほとんど何もありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメント コメントを追加したいと考えています。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを「関連ゲーム」として表示し、ユーザーが閲覧を続けられるようにします。現時点では完成度の高い実装ではなく、ユーザー体験 (UX) の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、優先度の高い別の Issue があります。

どちらも、優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、非同期で作業させている間に別の作業に集中し、後から成果をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると、Copilot は進捗を記録するドラフト プルリクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決方法のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業も、詳しく調べると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階を踏んで学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と、Copilot の作業を導く方法を学びました。すでにカスタム指示の演習を終えていれば、`.github/copilot-instructions.md` を実際に確認したはずです。まだの場合は、cloud agent に作業を割り当てる前に、指示ファイルを確認して、後でその影響を見られるようにしましょう。

実行中の Codespace がある場合はそこで、またはリポジトリの GitHub Web UI で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターで、`**/*.test.ts` に指示の適用範囲が限定されていることを確認します。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てると、作成されたプルリクエストに TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーが含まれていることを確認できます。これらの指示ファイルの効果は、後の演習で PR をレビューするときにもう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰が作業する場合でも、コードを作成するときは環境やセットアップ スクリプトが必要になることがあります。Copilot にタスクを割り当てる場合も同様です。Copilot はソフトウェア エンジニアのように作業します。

Cloud agent は、作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールや依存関係を使えるようにできます。このラボの流れを支援し、学習機会を提供するため、このファイルはあらかじめ構成されています。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、マイグレーションと初期データ投入済みの SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # セットアップ手順に必要な最小限の権限を設定します。Copilot には操作用のトークンが別途付与されます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順内からリポジトリをクローンする場合は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 単一の Astro アプリのビルドとテスト用に、ローカル SQLite データベースをマイグレーションして初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフロー ファイルと同じように見えますが、重要な点がいくつかあります。

- `copilot-setup-steps` という 1 つのジョブが含まれます。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使います。このトリガーにより、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するのを待たずに、正常に動作するか確認できます。

## ドキュメントを追加する

ドキュメントが重要だと理解していても、多くのプロジェクトでは情報が古かったり不足していたりします。この種の技術的負債は放置されやすく、生産性を低下させ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成が得意なので、この作業は Copilot cloud agent に割り当てるのに適しています。Copilot はバックグラウンドで必要なドキュメントを作成します。後の演習で成果を確認します。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した To Do リストが表示されます。

> [!NOTE]
> Copilot の To Do リストが PR に表示されるまで数分かかることがあります。Copilot は環境を作成して (前に説明したワークフローを実行し)、プロジェクトを分析し、問題に取り組む方法を判断しています。

13. リストを確認し、Copilot が実行しようとしているタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示を更新しないと、最新のインジケーターが見えない場合があります。

16. ライブ セッションをスクロールして Copilot の作業を確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成する様子を確認できます。

完了まで数分かかることがあります。Copilot cloud agent の主な目的は、タスクを非同期で実行し、その間に別の作業ができるようにすることです。この機能を使って、別のタスクを Copilot cloud agent に割り当てた後、アプリに機能を追加するコードを書きましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点の 1 つは、作業を分担できることです。デザイン チーム向けの関連ゲームの表示は、それほど時間がかからないかもしれませんが、その時間を別の作業に充てることができます。このタスクも Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに、Copilot が作業中であることを示す 👀 がまもなく表示されます。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組み始めました。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常に監視する必要はありません。作業が完了したらレビューできます。次はカスタムエージェントの作成と使用に取り組みましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期で作業させることができます。技術的負債の解消、新機能の作成、別のフレームワークからのコード移行などを Copilot に任せられます。

次の内容を確認しました。

- コード生成の環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に取り組めます。[Copilot cloud agent は MCP サーバーも使えます][cloud-agent-mcp]。前のモジュールで学んだカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

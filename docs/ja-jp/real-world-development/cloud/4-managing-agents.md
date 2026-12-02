---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー体験を改善して機能を追加する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクの進捗を監視することも重要です。

cloud agent に割り当てたタスクを管理するツールは複数あります。その 1 つが GitHub.com の[エージェント ページ][agents-page]です。この Mission Control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、作業中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

エージェントに高コントラストモードを作成させた後、チームはライトモードも追加するよい機会だと気付きました。サイトのスタイル更新と切り替え機能の実装をすでに行っているため、同じ作業に含めるのが自然です。エージェントに追加の指示を送り、高コントラストに加えてライトモードも実装させましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認しましょう。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方に表示されるタスクの一覧を確認します。次のタスクが表示されているはずです。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実施した作業を確認します。たとえば、次のような作業が表示されます。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更されたファイルを確認し、進捗を監視できます。

## Cloud agent に追加の指示を送る

アクティブなタスクを確認できたので、高コントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラストモードを追加しているセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission Control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中のセッションへの追加指示ダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業の流れに追加したことを確認します。

## Copilot に作業を続けさせる

前と同じように、Copilot は更新されたタスクに取り組みます。プロンプトを送信した時点で実行していた手順が終わると、新しい依頼をワークフローに追加します。

これまでと同様に、完了まで数分かかります。その間に、これまでに学んだことを振り返ってみましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクを監視して方向付ける中心的な場所である Copilot エージェント ページを確認しました。この Mission Control では、アクティブなタスクと完了したタスクを追跡し、実行中の作業を確認して、作業中のタスクの範囲や追加の指示を変更できます。

次の内容を確認しました。

- Mission Control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

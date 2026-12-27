# Zenn contents (public source)

Zenn の記事・本を管理する公開リポジトリです。ここに置いた原稿や画像は、Zenn での `published` 設定に関係なく GitHub で誰でも読めます。非公開の原稿や、有料の本などソースを公開したくないものは、別の private リポジトリで扱います。

## ローカルで使う

Node.js 22.13 以上と pnpm 11.19 以上（11 系）を用意し、リポジトリのルートで実行します。Zenn CLI と `articles/`・`books/` はセットアップ済みです。

```powershell
pnpm install --frozen-lockfile
pnpm exec zenn preview
```

プレビューは通常 <http://localhost:8000> で開けます。

## Codex Cloud

Linux のシェルで公開用リポジトリのルートに移動します。環境に用意された Node.js と pnpm を有効にして、まず版を確認します。たとえば、環境提供の `/workspace/.setup/activate` がある場合は、内容と提供元を確認して同じ Bash で `. /workspace/.setup/activate` を実行します。

```bash
node --version
pnpm --pm-on-fail=ignore --version
```

上の必要バージョンを満たす場合だけ次に進みます。`--pm-on-fail=ignore` は準備済みの pnpm を使い続けるための指定です。pnpm 自身の自動取得で、版の確認時にもロックファイルが書き換わる場合があります。初回または依存の変更後は `pnpm --pm-on-fail=ignore install --frozen-lockfile` で依存を揃えます。

```bash
pnpm --pm-on-fail=ignore run preview:cloud
```

Cloud の予約ポート 8000 を避け、通常は <http://127.0.0.1:4102> で待ち受けます。使用中なら CLI が次の番号を選ぶので、**起動ログの `Preview` に表示された URL** と対象の原稿を照合してください。手動で指定し直す場合は自分が起動したプロセスを Ctrl+C で終了し、空きポートを選んで、たとえば `pnpm --pm-on-fail=ignore exec zenn preview --host 127.0.0.1 --port 4112` とします。確認後は起動したシェルで Ctrl+C を押します。雛形を作るときも `pnpm --pm-on-fail=ignore exec zenn` に続けて下記のサブコマンドを指定します。

作業ブランチと draft PR も GitHub で誰でも読めます。公開可能な変更だけを送り、本人の指示があるときに下記の `main` 反映と Zenn 同期へ進みます。

## 原稿を作る

```powershell
pnpm exec zenn new:article --slug public-example-article
pnpm exec zenn new:book --slug public-example-book
```

記事は `articles/<slug>.md`、本は `books/<slug>/config.yaml` とチャプターの Markdown で管理します。記事・本の slug は 12〜50 文字の英小文字・数字・`-`・`_` を使います。記事の front matter と本の `config.yaml` にある `published` が Zenn での公開状態を決めます。CLI が作った値を、最初の push 前に確認してください。

公開前でも GitHub に置いてよい内容なら `published: false` で Zenn 上の下書きとして管理できます。ただし GitHub 上の原稿は公開されたままです。機密情報、他者の非公開情報、認証情報は含めません。

## 記事を推敲する

記事の新規作成と大きな改稿では、下書き後に [yomiyasu の推敲手順](docs/yomiyasu.md) を実行します。固定した v1.1.1 のスキル・参照資料・検査スクリプトをリポジトリに同梱しているため、Codex Cloud でも同じブランチを取得して使えます。Python 3.10 以上があれば検査でき、追加パッケージや新しい認証は不要です。

lint と diff の候補は原文と照合して判断し、スコアを正しさの保証や必須 100 点にはしません。コード、YAML、数値、条件、責任主体、断定の強さを保ち、公開前の Zenn プレビューと公開範囲の確認も行います。導入の検証は `python3 -B scripts/verify_yomiyasu.py` で実行できます（Windows では `python` でも実行可能）。

## プレビューの使い分け

作業ブランチも GitHub で公開されます。push 前に差分全体と出典、公開してよい内容かを必ず確認します。利用手順などの文書だけを直すときは、内容とリンクを点検すれば Zenn CLI を準備する必要はありません。

既存の下書きで、意味も Markdown の構造も変わらない本文の誤字だけを直すときは、原文との照合でプレビューを省けます。対象は記事の front matter または本の `config.yaml` が修正前後とも `published: false` で、公開予約がなく、連携先に同期しない作業に限ります。

新規投稿、公開済みの投稿、見出し・リンク・図・画像・数値・コード・設定の編集や、影響が分からない変更ではプレビューします。連携先へ原稿や画像を反映するときは、変更の大小にかかわらず最終稿をプレビューします。

## 更新・公開する

1. [上記の条件](#プレビューの使い分け) に沿って、[Cloud の手順](#codex-cloud) または PC の `pnpm exec zenn preview` で見出し、本文、画像、リンクの表示を確認します。
2. タイトル、リンク、画像、公開してよい内容、`published` の値を確認します。本は `config.yaml` のチャプター一覧と順序も確認します。
3. `git diff --check` と差分を確認してコミットします。同期を実施するときに `main` へ反映します。Zenn の[リポジトリ設定](https://zenn.dev/dashboard/deploys?tab=repo_settings)で、デプロイ対象が `main` であることを確認済みです（2026-09-23）。設定を変えた場合は push 先も合わせてください。
4. Zenn の[デプロイ履歴](https://zenn.dev/dashboard/deploys)で同期結果を確認します。`published: true` の記事・本は公開対象です。

ファイル名や本のディレクトリ名に使う slug を変えると、別の投稿として扱われます。Zenn の投稿を削除するときは、GitHub のファイルを消すだけでは足りません。Zenn の投稿管理画面でも削除してください。

2026-09-23 の確認時点で、PR での下書きデプロイは無効です。プレビューはローカルで行い、`main` に反映した後に Zenn のデプロイ結果を確認します。

## 参考

- [Zenn と GitHub の連携・デプロイ](https://zenn.dev/zenn/articles/connect-to-github)
- [Zenn CLI の使い方](https://zenn.dev/zenn/articles/zenn-cli-guide)

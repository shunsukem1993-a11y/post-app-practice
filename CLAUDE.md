# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

投稿を一覧・編集・削除する小さな Laravel 10 アプリ（post-app）。Tutorial 13〜15 の教材で、このアプリ 1 本を題材に設計・実装・仕組み化を進める。認証は Laravel Fortify、実行環境は Laravel Sail（Docker、MySQL）。

## コマンド

すべて Sail 経由で実行する（PHP・MySQL のバージョンは Sail コンテナが決める）。

```bash
./vendor/bin/sail up -d                       # 起動（http://localhost）
./vendor/bin/sail down                        # 停止
./vendor/bin/sail artisan migrate --seed      # テーブル作成＋練習用データ投入
./vendor/bin/sail artisan migrate:fresh --seed  # DB を作り直す
./vendor/bin/sail artisan test                # 全テスト
./vendor/bin/sail artisan test --filter=テストメソッド名またはクラス名   # 単一テスト
./vendor/bin/sail pint                        # コード整形（Laravel Pint）
./vendor/bin/sail npm run dev                 # Vite 開発サーバ
```

- テストは MySQL の `testing` データベースを使う（`phpunit.xml` で `DB_DATABASE=testing`。Sail の MySQL 初期化スクリプトが作成する）。
- 初回起動直後の `migrate` で「Connection refused」が出るのは MySQL の起動待ち。少し待って再実行する。

## アーキテクチャ

- **ルーティング**: `routes/web.php` のみ。`/posts` 系（index / edit / update / destroy）はすべて `auth` ミドルウェア内。投稿の新規作成・詳細表示ルートはまだ無い。
- **認証（Fortify）**: ログイン・登録・ログアウトのルートは Fortify が自動登録する（`routes/` には無い）。ビューは `FortifyServiceProvider` で `auth.login` / `auth.register` に紐付け、ユーザー作成ロジックは `app/Actions/Fortify/CreateNewUser.php`。ログイン後の遷移先は `config/fortify.php` の `home` と `RouteServiceProvider::HOME`（どちらも `/posts`）。
- **認可**: `app/Policies/PostPolicy.php` が「投稿者本人のみ update / delete 可」を定義。`AuthServiceProvider::$policies` は空で、Laravel のポリシー自動検出で `Post` に紐付いている。`PostController` は各アクションで `$this->authorize()` を呼び、他人の投稿は 403。一覧ビューでも同ポリシーで編集・削除ボタンの表示を切り替える。
- **データ**: `User` 1—n `Post` n—1 `Category`。バリデーションはコントローラ内の `$request->validate()`（FormRequest は未使用）。
- **シーダー**: `DatabaseSeeder` がカテゴリ 3 件（お知らせ・技術メモ・雑記）、ユーザー 7 人（`usera@example.com`・`userb@example.com`・`mio@example.com` など。パスワードはすべて `password`）、投稿 25 件を入れる。投稿の `created_at` は「現在から何時間前か」で決まる。README の「2 人・計 4 件」という説明は古く、シーダーの実際の内容とは合わない。

## ディレクトリの扱い

- `answers/`: Tutorial 13 の設計書の解答例。アプリのコードとは無関係で、実装作業では読まなくてよい。ファイル名の接頭辞は `post-`（この投稿アプリ）、`cafe-`（章末演習のカフェ注文アプリ）、`register-`（会員登録のテスト設計）。
- `docs/`: 学習者が自分で作る設計書。章ごとに `docs/13-N/` に置く（`answers/13-N/` と同じ構成）。図は draw.io（`.drawio`）と、書き出した `.png` をペアで置く。

## コミット

コミットメッセージは日本語で、チュートリアルの章に関わる作業は `13-2: ...` のように先頭に章番号を付ける。

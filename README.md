# Score Manager（生徒管理システム）

学校の先生が、生徒の情報とテストの成績をまとめて管理するための Web アプリです。
学習の課題として、PHP と MySQL で作りました。

![生徒一覧](docs/images/student-list.png)

## できること

- **ログイン／ログアウト**（ログインしていないと各画面に入れない）
- **生徒一覧**：氏名・ふりがな・クラスで検索、20人ずつページ送り、まとめて削除
- **生徒の新規登録**：入力 → 確認の2段階。顔写真のアップロード（ドラッグ＆ドロップ対応）
- **生徒の詳細**：個人情報の編集・削除、テストごとの成績（5教科）の入力・保存・削除、合計点と平均点の自動計算

| ログイン | 生徒の新規登録 |
|---|---|
| ![ログイン](docs/images/login.png) | ![新規登録](docs/images/student-form.png) |

![生徒の詳細と成績](docs/images/student-detail.png)

## 使った技術

| 分類 | 技術 |
|---|---|
| 言語 | PHP 8.4、JavaScript、HTML／CSS |
| データベース | MySQL 8.4 |
| 環境 | Docker（docker compose）、phpMyAdmin |
| その他 | Git／GitHub |

フレームワークは使わず、データベースへの接続（PDO）、ログイン、入力チェック、CSRF 対策のトークン、画像アップロードを実装しています。

## 設計

作り始める前に、画面機能一覧、画面のモックアップ、テーブル設計書、ER図を作りました。

### 画面

生徒一覧と生徒の詳細を、モックアップと完成した画面で並べています。

| モックアップ | 完成した画面 |
|---|---|
| ![生徒一覧のモックアップ](docs/images/mockup-student-list.png) | ![生徒一覧](docs/images/student-list.png) |
| ![生徒の詳細のモックアップ](docs/images/mockup-student-detail.png) | ![生徒の詳細と成績](docs/images/student-detail.png) |

ほかの画面のモックアップ：[ログイン](docs/images/mockup-login.png)・[生徒情報の入力](docs/images/mockup-student-form.png)・[入力内容の確認](docs/images/mockup-student-confirm.png)

### データベース

完成したアプリに合わせたER図です。点数（scores）は、どの生徒の・どのテストの・どの科目の点数かを、3つの外部キーで表しています。

![ER図](docs/images/er-diagram.svg)

## 工夫したところ

フレームワークを使わずに作ったため、安全対策を自分で書き足しました。

- **エスケープ**：画面に出す値の記号を無害な文字に置き換え、悪意のあるスクリプトが動かないようにした（XSS 対策）
- **トークン**：フォームに合言葉を埋め込み、自分のサイトから送られたものかを確かめるようにした（CSRF 対策）
- **プレースホルダー**：SQL に値を直接つなげず後から当てはめ、SQL インジェクションを防いだ

## 動かし方

1. `.env.example` をコピーして `.env` を作る（`cp .env.example .env`）
2. `docker compose up -d` でコンテナを起動する
3. phpMyAdmin（http://localhost:8080）を開き、`scoremanager` データベースに `scoremanager.sql` をインポートする
4. サンプルデータの写真を `work/public/uploads/` にコピーする（`cp sample-photos/* work/public/uploads/`）
5. http://localhost を開いてログインする
   - メールアドレス：teacher@example.com
   - パスワード：teacher1234（お試し用）

## フォルダ構成

```
.
├── docker-compose.yml
├── mysql/             MySQL の設定
├── php/               PHP の設定
├── sample-photos/     サンプルデータの生徒の写真（uploads にコピーして使う）
├── scoremanager.sql   テーブルとサンプルデータ（生徒150人分・架空の名前）
└── work/
    ├── app/           クラス（生徒・成績・ユーザー・画像アップロードなど）
    └── public/        画面（PHP）と CSS／JavaScript
```

# 機能実装 詳細設計書: 顧客管理

AI ツールを使う場合は [docs/rules.md](rules.md) とあわせて参照してください。

## 1. 基本情報

| 項目 | 記入内容 |
| --- | --- |
| 機能名 | 顧客データの登録・一覧・編集 |
| 担当者 | `@yuukikozakai3026-ctrl` |
| 作業ブランチ名 | `feat/customer-crud` |
| 関連 Issue / PR | なし |
| ステータス | 設計中 |
| 機能の概要・目的 | 予約する顧客の氏名・電話番号・アレルギー等を登録し、確認・修正できるようにする。 |

## 2. スコープと完了条件

### 今回実装すること
- 顧客の一覧表示、新規登録、編集

### 今回は対象外とすること
- 顧客の削除、検索
- 統計・グラフ表示（第11回）

### 完了条件（Acceptance Criteria）
- [ ] `/customers/` に登録済み顧客の一覧が表示される
- [ ] `/customers/add` から登録すると DB に保存され、一覧に反映される
- [ ] `/customers/edit/<id>` から更新すると変更が保存される
- [ ] 不正な入力や存在しない ID でもアプリがクラッシュしない

## 3. データ設計（モデル・DB）

- データベース: SQLite（`my_database.db`） / ORM: Peewee
- 対象区分: `[x] 新規モデル作成`

### 3.1 モデル定義
- モデルクラス名: `Customer`
- ファイルパス: `models/customer.py`
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約・初期値 | 外部キー | 説明・入力例 |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | AutoField（自動） | PK | - | 自動採番 |
| `name` | 氏名 | `CharField` | 必須、50文字以内 | - | 山田太郎 |
| `phone_number` | 電話番号 | `CharField` | 必須、数字とハイフン、数字は10〜11桁 | - | 090-1234-5678 |
| `note` | アレルギー・備考 | `TextField` | 任意（初期値は空文字）、500文字以内 | - | えびアレルギー |

### 3.2 既存モデルの参照・集計条件
- なし。一覧は `Customer.select().order_by(Customer.id)` で取得する。

## 4. 画面・ルーティング設計

- Blueprint: `customer`（変数名 `customer_bp`） / `url_prefix`: `/customers`
- ルートファイル: `routes/customer.py`

### 4.1 エンドポイント一覧

| URL パス | メソッド | 関数名 | テンプレート | 処理概要 |
| --- | --- | --- | --- | --- |
| `/customers/` | GET | `list` | `customer_list.html` | 一覧表示 |
| `/customers/add` | GET, POST | `add` | `customer_add.html` | 登録 |
| `/customers/edit/<int:customer_id>` | GET, POST | `edit` | `customer_edit.html` | 更新 |

### 4.2 画面ごとの詳細

#### 一覧画面
- 表示項目: 編集リンク、ID、氏名、電話番号、アレルギー・備考
- リンク: HOME、新規顧客追加、編集
- 0件時: 「登録データがありません」

#### 新規登録画面

| ラベル | `name` 属性 | 入力種別 | 必須・制約 |
| --- | --- | --- | --- |
| 氏名 | `name` | `input type="text"` | 必須、50文字以内 |
| 電話番号 | `phone_number` | `input type="tel"` | 必須 |
| アレルギー・備考 | `note` | `textarea` | 任意、500文字以内 |

- 成功時: `/customers/` へリダイレクト

#### 編集画面
- 現在の値を各入力欄に表示する。項目は新規登録と同じ。
- 成功時: `/customers/` へリダイレクト

## 5. 処理フロー・入力チェック・エラー処理

### 5.1 処理の流れ（正常系）
1. GET でフォームを表示する
2. POST で値を受け取り、前後の空白を除いて入力チェックする
3. `Customer.create(...)` または `save()` で保存し、`url_for('customer.list')` へリダイレクトする

### 5.2 バリデーション・エラー時の挙動

| 想定ケース | 期待する挙動 |
| --- | --- |
| 氏名・電話番号が空、空白のみ | 保存せず、入力値を残してエラー表示 |
| 電話番号の形式不正 | 保存せずエラー表示 |
| 文字数超過 | 保存せずエラー表示（サーバー側でも確認） |
| 存在しない ID の編集 | 一覧へリダイレクト |
| 外部キー参照先が0件 | 該当なし |

## 6. 変更・作成するファイルと外部依存

### 6.1 担当ファイル
- [ ] `models/customer.py`（新規）
- [ ] `routes/customer.py`（新規）
- [ ] `templates/customer_list.html`（新規）
- [ ] `templates/customer_add.html`（新規）
- [ ] `templates/customer_edit.html`（新規）

### 6.2 共通ファイルへの影響（リーダーへ事前共有）
- [x] `models/__init__.py`
- [x] `routes/__init__.py`
- [x] `templates/index.html`
- [ ] `app.py`
- [ ] `static/base-style.css`
- [ ] `requirements.txt`

### 6.3 追加パッケージ
- なし

## 7. 動作確認チェックリスト

- 起動: `python app.py` → `http://localhost:8080`

### 機能確認
- [ ] 一覧が0件・複数件の両方で表示される
- [ ] 登録結果が一覧に表示される
- [ ] 編集画面に既存値が表示され、更新が反映される
- [ ] 5.2 の異常系が想定どおり動作する
- [ ] 既存の他画面が壊れていない

### PR 作成前チェック
- [ ] ブランチ名・コミットメッセージのプレフィックスを確認した
- [ ] 最新の `main` を取り込んでいる
- [ ] `git status` / `git diff` で不要ファイルがないことを確認した
- [ ] **PR の作成先が自分たちのグループリポジトリで、fork 元（`AIT-OOP2-2026/webapp-G00`）ではない**
- [ ] CI の成功を確認してからマージする

## 8. 備考・引き継ぎメモ
- 文字数の上限と電話番号の形式は仮の値。チームで確認する。
- 上限値はコード内で名前付き定数にする。
- 予約機能が `Customer` を参照するため、先に実装する。
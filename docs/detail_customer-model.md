# 機能実装 詳細設計書

---

## 1. 基本情報

| 項目 | 記入内容 |
| --- | --- |
| 機能名 | 顧客データベースのモデル設計 |
| 担当者 | `@yuukikozakai3026-ctrl` |
| 作業ブランチ名 | `feat/customer-crud` |
| 関連 Issue / PR | #3 |
| ステータス | レビュー待ち |
| 機能の概要・目的 | `user.py`を予約管理アプリ用に書き換える |

---

## 2. スコープと完了条件

### 今回実装すること
- `user.py`を予約管理アプリ用に書き換える
- ファイル名: `customer.py`
- クラス名: `Customer`
- データベースに含める内容
  - 氏名
  - 電話番号
  - アレルギー
  - 備考

### 今回は対象外とすること
- 実装は別ブランチで行う

### 完了条件（Acceptance Criteria）
> 何ができれば実装完了とみなすか、動作確認できる形で記入します。

- [ ] （実装ブランチにて）`models/customer.py` に `Customer` クラス（`name`、`phone_number`、`allergy`、`notes`）が定義されている
- [ ] （実装ブランチにて）`Customer` に対して登録・取得・更新ができ、任意項目（`allergy`、`notes`）が空の場合や必須項目未入力・存在しない ID 指定などの異常系でアプリがクラッシュせず想定どおり動作する

---

## 3. データ設計（モデル・DB）

- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 対象区分: `[x] 新規モデル作成` / `[x] 既存モデルの変更`（既存の `models/user.py` を予約管理アプリ向けに `models/customer.py` へ書き換え、必要に応じて `models/__init__.py` 等も更新する）

### 3.1 モデル定義（新規作成・変更がある場合）

- **モデルクラス名**: `Customer`
- **ファイルパス**: `models/customer.py`
- **共通登録先**: `models/__init__.py` の `MODELS` リストへ `Customer` を追加（`User` からの置き換え時はチーム合意のうえで `User` を外す）

| フィールド名（英語） | 表示名（日本語） | Peewee 型 | 制約・初期値 | 外部キー参照先 | 説明・入力例 |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | PK | - | Peewee が自動採番 |
| `name` | 氏名 | `CharField` | 必須（`null=False`, `max_length=50`） | - | 顧客の氏名（50文字以内。定数 `MAX_NAME_LENGTH = 50` で管理、例: `山田 太郎`） |
| `phone_number` | 電話番号 | `CharField` | 必須（`null=False`, `max_length=20`） | - | 数字とハイフンのみ、数字部分は 10〜11 桁（定数 `PHONE_MIN_DIGITS = 10` / `PHONE_MAX_DIGITS = 11` で管理）。先頭 `0` 落ち防止のため文字列型（例: `090-1234-5678`） |
| `allergy` | アレルギー | `CharField` | 任意（`default=''`, `max_length=200`） | - | 食物アレルギー等の情報（200文字以内。定数 `MAX_ALLERGY_LENGTH = 200` で管理、例: `えび、かに`、なしの場合は空文字） |
| `notes` | 備考 | `TextField` | 任意（`default=''`） | - | 席の希望や配慮事項などの自由記述（500文字以内。定数 `MAX_NOTES_LENGTH = 500` で管理、例: `窓際席希望`） |

> **よく使う Peewee 型**: `CharField`（文字列） / `TextField`（長文文字列） / `IntegerField`（整数） / `DecimalField`・`FloatField`（小数） / `DateField`・`DateTimeField`（日付・日時） / `BooleanField`（真偽値） / `ForeignKeyField`（リレーション）

### 3.2 既存モデルの参照・集計条件（既存データを使う場合）

- **参照するモデル**: なし（`Customer` モデル単体は他モデルへの外部キーを持たない）
- **取得・並び替え条件**:
  - 一覧取得時は `Customer.select().order_by(Customer.id)` を使用し、ID 昇順で表示順を安定させる。
- **既存コードからの参照影響**:
  - 現状は `models/__init__.py`、`models/order.py`（`Order.user = ForeignKeyField(User, ...)`）、`routes/user.py`、`routes/order.py`、`templates/index.html`、`templates/order_*.html` が `User` を参照している。
  - `User` を削除して `Customer` へ置き換える場合は、他担当の予約（旧 `Order`）モデル・ルート側の参照先もあわせて変更が必要（段階的に移行する場合は一時的に `User` を残し、`Customer` だけを先行追加する方針も可）。

---

## 4. 画面・ルーティング（Blueprint）設計

- **Blueprint 名 / `url_prefix`**: `customer` / `/customers`
- **ルートファイルパス**: `routes/customer.py`（登録先: `routes/__init__.py` の `blueprints`）

### 4.1 エンドポイント一覧

| URL パス | HTTP メソッド | ルート関数名 | 使用テンプレート | 処理概要 |
| --- | --- | --- | --- | --- |
| `/customers/` | `GET` | `list` | `templates/customer_list.html` | 顧客一覧を表示する |
| `/customers/add` | `GET`, `POST` | `add` | `templates/customer_add.html` | 顧客登録画面の表示・新規登録処理 |
| `/customers/edit/<int:customer_id>` | `GET`, `POST` | `edit` | `templates/customer_edit.html` | 顧客編集画面の表示・更新処理 |

### 4.2 画面ごとの詳細

#### 画面 1: 顧客一覧画面（`templates/customer_list.html`）
- **表示する項目**: 編集リンク、氏名（`name`）、電話番号（`phone_number`）、アレルギー（`allergy`）、備考（`notes`）
- **リンク・ボタンと遷移先**:
  - 「新規顧客追加」→ `/customers/add`
  - 「編集」→ `/customers/edit/<customer_id>`
  - 「HOME」→ `/`
- **データ 0 件時の表示**: 「登録されている顧客がありません」とメッセージを表示する

#### 画面 2: 顧客新規登録画面（`templates/customer_add.html`）
- **フォーム入力項目**:

| ラベル（表示名） | HTML `name` 属性 | 入力種別（`input` / `select` 等） | 必須・制約 | 選択肢の取得元 / 備考 |
| --- | --- | --- | --- | --- |
| 氏名 | `name` | `<input type="text">` | 必須（`required`、`maxlength="50"`） | 前後の空白を除去して保存（50文字以内） |
| 電話番号 | `phone_number` | `<input type="tel">` | 必須（`required`） | 数字とハイフンのみ、数字部分は 10〜11 桁（例: `090-1234-5678`） |
| アレルギー | `allergy` | `<input type="text">` | 任意（`maxlength="200"`） | 200文字以内、未入力時は空文字 `""` として保存 |
| 備考 | `notes` | `<textarea>` | 任意（`maxlength="500"`） | 500文字以内、未入力時は空文字 `""` として保存 |

- **送信先・成功時の遷移**: `POST /customers/add` → 保存後に `/customers/` へリダイレクト

#### 画面 3: 顧客編集画面（`templates/customer_edit.html`）
- **初期表示する値**: 対象 `Customer` レコードの `name`、`phone_number`、`allergy`、`notes` を各入力欄（`value` または `<textarea>` 内）に反映
- **編集可能な項目**: 画面 2 と同様（氏名、電話番号、アレルギー、備考）
- **送信先・成功時の遷移**: `POST /customers/edit/<customer_id>` → 更新後に `/customers/` へリダイレクト

---

## 5. 処理フロー・入力チェック・エラー処理

### 5.1 処理の流れ（正常系）
1. モデル初期化時（`app.py` 起動時）に `initialize_database()` 経由で `Customer` テーブルが `my_database.db` に作成される。
2. 画面実装時は、`GET /customers/` で `Customer.select().order_by(Customer.id)` により ID 昇順で全件を取得し、一覧画面に表示する。
3. `POST /customers/add` でフォーム値を受け取り、入力チェック（前後空白除去・必須確認・電話番号形式・文字数上限）後に `Customer.create(name=..., phone_number=..., allergy=..., notes=...)` で DB に保存し、`url_for('customer.list')` へリダイレクトする。
4. `POST /customers/edit/<customer_id>` で `Customer.get_or_none(Customer.id == customer_id)` により対象を取得し、同様の入力チェック後に各フィールドを更新・`customer.save()` して一覧画面へリダイレクトする。

### 5.2 バリデーション・境界値・エラー時の挙動

| 想定ケース | 期待する挙動 |
| --- | --- |
| 必須項目（氏名・電話番号）が空・空白のみ | HTML `required` に加え、サーバー側でも `.strip()` 後の空文字を判定し、空の場合は保存せずエラーメッセージを表示して再入力を促す |
| 電話番号の形式不正・桁数範囲外 | 名前付き定数（`PHONE_MIN_DIGITS = 10`、`PHONE_MAX_DIGITS = 11` 等）を用いて、数字とハイフン以外の文字を含む場合やハイフン除去後の数字部分が 10〜11 桁以外の場合は保存せずエラーメッセージを表示して再入力を促す。先頭 `0` が欠落しないよう文字列として扱う |
| 文字数上限の超過（氏名 50 文字・アレルギー 200 文字・備考 500 文字） | 名前付き定数（`MAX_NAME_LENGTH = 50`、`MAX_ALLERGY_LENGTH = 200`、`MAX_NOTES_LENGTH = 500`）で文字数チェックを行い、上限超過時は保存せずエラーメッセージを表示して再入力を促す |
| 任意項目（アレルギー・備考）が未入力 | `request.form.get('allergy', '')` のように取得し、空文字 `""` としてエラーなく保存する（`KeyError` を防ぐ） |
| 編集画面で存在しない ID を指定 | `Customer.get_or_none(Customer.id == customer_id)` で `None` を判定し、一覧画面（`/customers/`）へリダイレクトしてクラッシュを防ぐ |
| 外部キー参照先のデータが 0 件のとき | `Customer` モデル自体は外部キーを持たないため該当なし（予約モデル側から `Customer` を参照する際は、顧客 0 件時に先に顧客登録を促す案内が必要） |

---

## 6. 変更・作成するファイルと外部依存

### 6.1 担当ファイル（新規作成・変更）
- [ ] `models/customer.py`（新規作成：`models/user.py` をベースに `Customer` モデルを作成）
- [ ] `models/user.py`（置き換え対象：チーム合意のうえで削除するか移行期間中は残すか決定）
- [ ] `routes/customer.py`（新規作成・画面実装まで含む場合）
- [ ] `templates/customer_list.html`（新規作成・画面実装まで含む場合）
- [ ] `templates/customer_add.html`（新規作成・画面実装まで含む場合）
- [ ] `templates/customer_edit.html`（新規作成・画面実装まで含む場合）

### 6.2 共通ファイルへの影響（競合しやすいファイル）
> 編集が必要なものにチェックを入れ、リーダーまたはチームへ事前共有してください。

- [x] `models/__init__.py`（`MODELS` への `Customer` モデルの追加・import 追加）
- [ ] `models/order.py`（`User` を外部キー参照しているため、`User` を削除・置換する場合は予約担当と調整）
- [ ] `routes/__init__.py`（`routes/customer.py` を作成する場合に `blueprints` へ `customer_bp` を追加）
- [ ] `routes/order.py`（`User` を参照しているため、`User` を削除・置換する場合は予約担当と調整）
- [ ] `templates/index.html`（トップページの「ユーザー（顧客）」リンク先を `customer.list` 等へ変更する場合）
- [ ] `app.py`（変更不要：`MODELS` と `blueprints` を自動で読み込むため）
- [ ] `static/base-style.css`（変更不要）
- [ ] `requirements.txt`（変更不要）

### 6.3 追加パッケージ（必要な場合のみ）
> 追加する場合は、事前にパッケージ名・バージョン・理由をチームへ共有して承認を得てください（[docs/rules.md](rules.md) 参照）。

- なし（既存の `Flask==3.1.3` および `peewee==4.5.3` のみで実装可能）

---

## 7. 動作確認チェックリスト

- **確認環境・起動コマンド**: `python app.py` → `http://localhost:8080`

### 機能確認
- [ ] `python app.py` 起動時にエラーが出ず、`my_database.db` に `customer` テーブルが生成される
- [ ] `Customer.create(...)` で「氏名・電話番号・アレルギー・備考」の登録・取得・更新ができる（アレルギー・備考が空文字のケースを含む）
- [ ] （画面実装まで含む場合）一覧画面がエラーなく表示される（データ 0 件・複数件の両方）
- [ ] （画面実装まで含む場合）新規登録・編集で DB に保存・更新され、一覧画面に正しく反映される
- [ ] 5.2 に記載した異常系・境界値ケース（必須項目空文字、存在しない ID 指定等）が想定どおり動作する
- [ ] 既存の他画面（トップページや他メンバーの機能）が壊れていない

### PR 作成前チェック
- [ ] ブランチ名とコミットメッセージに `feat` / `fix` / `docs` / `delete` のプレフィックスを付け、内容が直感的に分かるようにした（例: ブランチ `feat/order-crud`、コミット `feat: 注文の登録画面を追加`）
- [ ] 最新の `main` を取り込んでいる
- [ ] `git status` / `git diff` を確認し、不要ファイル（`my_database.db` や講義資料等）が含まれていない
- [ ] **【厳守】PR の作成先が自分たちのグループリポジトリであり、fork 元（`AIT-OOP2-2026/webapp-G00`）ではないことを確認した**
- [ ] PR 作成後、GitHub Actions の CI（`.github/workflows/ci.yml`）が成功していることを確認してからマージする



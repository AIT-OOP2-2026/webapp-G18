# 機能実装 詳細設計書: 予約管理

AI ツールを使う場合は [docs/rules.md](rules.md) とあわせて参照してください。

## 1. 基本情報

| 項目 | 記入内容 |
| --- | --- |
| 機能名 | 予約データの登録・一覧・編集 |
| 担当者 | `@momiji-jp` |
| 作業ブランチ名 | `feat/reservation-crud` |
| 関連 Issue / PR | なし |
| ステータス | 設計中 |
| 機能の概要・目的 | 顧客とコースを紐づけ、予約日時・人数・状況を管理できるようにする。 |

## 2. スコープと完了条件

### 今回実装すること
- 予約の一覧表示、新規登録、編集（状況の変更を含む）

### 今回は対象外とすること
- 予約の削除（取り消しは状況を「キャンセル」にする）
- 席数や重複予約の管理
- 売上などの統計・グラフ（第11回）

### 完了条件（Acceptance Criteria）
- [ ] `/reservations/` に予約一覧が表示される
- [ ] `/reservations/add` から登録すると DB に保存され、一覧に反映される
- [ ] `/reservations/edit/<id>` から更新すると変更が保存される
- [ ] 不正な入力や存在しない ID でもアプリがクラッシュしない

## 3. データ設計（モデル・DB）

- データベース: SQLite（`my_database.db`） / ORM: Peewee
- 対象区分: `[x] 新規モデル作成` / `[x] 既存モデルの参照のみ`（`Customer`, `Course`）

### 3.1 モデル定義
- モデルクラス名: `Reservation`
- ファイルパス: `models/reservation.py`
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約・初期値 | 外部キー | 説明・入力例 |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | AutoField（自動） | PK | - | 自動採番 |
| `customer` | 顧客 | `ForeignKeyField` | 必須、`backref='reservations'` | `Customer` | 登録済み顧客から選択 |
| `course` | コース料理 | `ForeignKeyField` | 必須、`backref='reservations'` | `Course` | 登録済みコースから選択 |
| `reserved_at` | 予約日時 | `DateTimeField` | 必須 | - | 2027-01-15 18:30 |
| `party_size` | 人数 | `IntegerField` | 必須、1〜20 の整数 | - | 4 |
| `status` | 予約状況 | `CharField` | 必須、初期値 `reserved` | - | `reserved`（予約済） / `visited`（来店済） / `cancelled`（キャンセル） |

### 3.2 既存モデルの参照条件
- 選択肢: `Customer.select()` と `Course.select()` を全件取得する
- 一覧: `Customer`・`Course` を結合し、`reserved_at` の昇順で取得する

## 4. 画面・ルーティング設計

- Blueprint: `reservation`（変数名 `reservation_bp`） / `url_prefix`: `/reservations`
- ルートファイル: `routes/reservation.py`

### 4.1 エンドポイント一覧

| URL パス | メソッド | 関数名 | テンプレート | 処理概要 |
| --- | --- | --- | --- | --- |
| `/reservations/` | GET | `list` | `reservation_list.html` | 一覧表示 |
| `/reservations/add` | GET, POST | `add` | `reservation_add.html` | 登録 |
| `/reservations/edit/<int:reservation_id>` | GET, POST | `edit` | `reservation_edit.html` | 更新 |

### 4.2 画面ごとの詳細

#### 一覧画面
- 表示項目: 編集リンク、ID、予約日時、顧客名、コース名、人数、予約状況
- リンク: HOME、新規予約追加、編集
- 0件時: 「登録データがありません」

#### 新規登録画面

| ラベル | `name` 属性 | 入力種別 | 必須・制約 | 選択肢の取得元 |
| --- | --- | --- | --- | --- |
| 顧客 | `customer_id` | `select` | 必須 | `Customer`（氏名と電話番号を表示） |
| コース料理 | `course_id` | `select` | 必須 | `Course` |
| 予約日時 | `reserved_at` | `input type="datetime-local"` | 必須、現在より後 | - |
| 人数 | `party_size` | `input type="number"` | 必須、1〜20 | - |

- 状況は入力させず `reserved` で登録する
- 成功時: `/reservations/` へリダイレクト

#### 編集画面
- 現在の値を各入力欄と `selected` に反映する
- 新規登録の項目に加え、予約状況（`status`、`select`）を編集できる
- 過去の予約を「来店済」にできるよう、日時の「現在より後」の条件は適用しない
- 成功時: `/reservations/` へリダイレクト

## 5. 処理フロー・入力チェック・エラー処理

### 5.1 処理の流れ（正常系）
1. GET で `Customer`・`Course` を取得してフォームを表示する
2. POST で値を受け取り、入力チェックする
3. `Reservation.create(...)` または `save()` で保存し、`url_for('reservation.list')` へリダイレクトする

### 5.2 バリデーション・エラー時の挙動

| 想定ケース | 期待する挙動 |
| --- | --- |
| 必須項目が空・未選択 | 保存せず、入力値を残してエラー表示 |
| 日時の形式不正、新規登録で過去の日時 | 保存せずエラー表示 |
| 人数が整数でない、0以下、21以上 | 保存せずエラー表示 |
| 存在しない顧客・コースの ID が送られた | `get_or_none` で確認し、保存せずエラー表示 |
| 状況が選択肢以外の値 | 保存せずエラー表示 |
| 存在しない予約 ID の編集 | 一覧へリダイレクト |
| 顧客またはコースが0件 | 登録ボタンを無効にし、先に登録するためのリンクを表示 |

## 6. 変更・作成するファイルと外部依存

### 6.1 担当ファイル
- [ ] `models/reservation.py`（新規）
- [ ] `routes/reservation.py`（新規）
- [ ] `templates/reservation_list.html`（新規）
- [ ] `templates/reservation_add.html`（新規）
- [ ] `templates/reservation_edit.html`（新規）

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
- [ ] 5.2 の異常系と人数の境界値が想定どおり動作する
- [ ] 既存の他画面が壊れていない

### PR 作成前チェック
- [ ] ブランチ名・コミットメッセージのプレフィックスを確認した
- [ ] 最新の `main` を取り込んでいる
- [ ] `git status` / `git diff` で不要ファイルがないことを確認した
- [ ] **PR の作成先が自分たちのグループリポジトリで、fork 元（`AIT-OOP2-2026/webapp-G00`）ではない**
- [ ] CI の成功を確認してからマージする

## 8. 備考・引き継ぎメモ
- 人数の上限20は仮の値。店舗の想定に合わせて確認する。
- `Customer` と `Course` の実装後に結合して確認する。
- 第11回の見込み売上は「コース料金 × 人数」（キャンセルを除く想定）。料金を改定すると過去分の金額も変わるため、必要なら予約時の料金を保存する項目の追加を検討する。
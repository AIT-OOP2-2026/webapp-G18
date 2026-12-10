# DB 設計: 顧客（Customer）

## モデル定義
- モデルクラス名: `Customer`
- ファイルパス: `models/customer.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `name` | 氏名 | `CharField` | 必須、50文字以内 | なし | - |
| `phone_number` | 電話番号 | `CharField` | 必須、数字とハイフン、数字は10〜11桁 | なし | - |
| `note` | アレルギー・備考 | `TextField` | 任意（NULL 不可、未入力は空文字）、500文字以内 | `''` | - |

## リレーション
- `Customer` 1 : 多 `Reservation`（`Reservation.customer` が参照、逆参照は `customer.reservations`）

## JOIN・並び順の前提
- JOIN なし
- 並び順: `id` の昇順

## 制約の扱い
- 文字数と電話番号の形式は DB では強制されないため、保存前にアプリ側で確認する。
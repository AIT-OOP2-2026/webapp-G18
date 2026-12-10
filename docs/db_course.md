# DB 設計: コース料理（Course）

## モデル定義
- モデルクラス名: `Course`
- ファイルパス: `models/course.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `name` | コース名 | `CharField` | 必須、50文字以内 | なし | - |
| `category` | 区分 | `CharField` | 必須、`lunch`（ランチ） / `dinner`（ディナー） | なし | - |
| `price` | 1人あたり料金（円） | `IntegerField` | 必須、1〜1,000,000 | なし | - |
| `description` | 内容メモ | `TextField` | 任意（NULL 不可、未入力は空文字）、500文字以内 | `''` | - |

## リレーション
- `Course` 1 : 多 `Reservation`（`Reservation.course` が参照、逆参照は `course.reservations`）

## JOIN・並び順の前提
- JOIN なし
- 並び順: `id` の昇順

## 制約の扱い
- 文字数、区分の選択肢、料金の範囲は、この定義だけでは DB で強制されないため、保存前にアプリ側で確認する。
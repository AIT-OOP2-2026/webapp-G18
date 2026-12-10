# DB 設計: 予約（Reservation）

## モデル定義
- モデルクラス名: `Reservation`
- ファイルパス: `models/reservation.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`（`Customer`、`Course` の後に追加）

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `customer` | 顧客 | `ForeignKeyField` | 必須、`backref='reservations'` | なし | `Customer.id` |
| `course` | コース料理 | `ForeignKeyField` | 必須、`backref='reservations'` | なし | `Course.id` |
| `reserved_at` | 予約日時 | `DateTimeField` | 必須 | なし | - |
| `party_size` | 人数 | `IntegerField` | 必須、1〜20 | なし | - |
| `status` | 予約状況 | `CharField` | 必須、`reserved`（予約済） / `visited`（来店済） / `cancelled`（キャンセル） | `'reserved'` | - |

## リレーション
- `Customer` 1 : 多 `Reservation`
- `Course` 1 : 多 `Reservation`
- DB 上の外部キー列名は `customer_id`、`course_id`

## JOIN・並び順の前提
- `Customer` と `Course` を内部結合する
- 並び順: `reserved_at` の昇順

```python
(Reservation
 .select(Reservation, Customer, Course)
 .join(Customer)
 .switch(Reservation)
 .join(Course)
 .order_by(Reservation.reserved_at))
```

## 制約の扱い
- 人数の範囲と状況の選択肢は、この定義だけでは DB で強制されないため、保存前にアプリ側で確認する。
- 現在の `models/db.py` は SQLite の外部キー制約を有効にしていないため、参照先の存在もアプリ側で確認する。
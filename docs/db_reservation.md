# DB 設計: 予約（Reservation）

## 全体図

```mermaid
erDiagram
    customer ||--o{ reservation : "customer_id"
    course ||--o{ reservation : "course_id"
```

## モデル定義
- モデルクラス名: `Reservation`
- ファイルパス: `models/reservation.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`（`Customer`、`Course` の後に追加）

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `customer` | 顧客 | `ForeignKeyField` | `null=False`、必須、`backref='reservations'`、`on_delete='RESTRICT'` | なし | `Customer.id` |
| `course` | コース料理 | `ForeignKeyField` | `null=False`、必須、`backref='reservations'`、`on_delete='RESTRICT'` | なし | `Course.id` |
| `reserved_at` | 予約日時 | `DateTimeField` | `null=False`、必須 | なし | - |
| `party_size` | 人数 | `IntegerField` | `null=False`、必須、1〜20の整数 | なし | - |
| `status` | 予約状況 | `CharField` | `max_length=20`、`null=False`、必須、`reserved`（予約済） / `visited`（来店済） / `cancelled`（キャンセル） | `'reserved'` | - |

## リレーション
- `Customer` 1 : 多 `Reservation`
- `Course` 1 : 多 `Reservation`
- DB 上の外部キー列名は `customer_id`、`course_id`

## 外部キーの削除方針
- 予約履歴と売上データを守るため、予約から参照されている顧客・コースは削除不可（`on_delete='RESTRICT'`）とする。
- SQLite でこの制約が働くのは、外部キー制約（`pragmas={'foreign_keys': 1}`）を有効にした場合のみ。

## 予約日時の扱い
- `<input type="datetime-local">` の値（`YYYY-MM-DDTHH:MM`）は文字列のまま保存せず、Python の `datetime` に変換してから Peewee へ渡す。
- タイムゾーン情報を持たない（naive な）日本時間として扱う。

## 定数
- `models/reservation.py` に次の定数を定義し、ルートや第11回の集計では import して参照する。

```python
STATUS_RESERVED = 'reserved'
STATUS_VISITED = 'visited'
STATUS_CANCELLED = 'cancelled'
```

- 人数の下限（1）と上限（20）も名前付き定数で管理する。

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

## 共通ルール
- `class Meta: database = db` を指定する。テーブル名は Peewee デフォルトの `reservation`（SQLite の予約語ではない）。
- インデックスは `ForeignKeyField` の自動作成分（`customer_id`、`course_id`）のみとする。演習規模のため、`reserved_at` と `status` には付けない。
- `db.create_tables(MODELS, safe=True)` は、既存テーブルのカラム追加・改名・型や制約の変更を反映しない。定義を変更した場合は、ローカルの `my_database.db` を作り直す（登録済みデータは失われるため、削除や退避は作業者が確認してから行う）。

## 第11回の集計の前提
- 見込み売上は、キャンセルを除いた `Course.price_per_person * Reservation.party_size` の合計とする。
- 対象の予約が0件の場合、SQL の `SUM` は `None` を返すため、`0` として扱う。

```python
total = (Reservation
         .select(fn.SUM(Course.price_per_person * Reservation.party_size))
         .join(Course)
         .where(Reservation.status != STATUS_CANCELLED)
         .scalar()) or 0
```

- 第10回では `Reservation` に単価列（`unit_price`）を持たせない。そのため、料金を改定すると過去の予約の金額も変わる。単価の保存は、必要なら第11回で検討する。
- 状況別は `status`、日別・月別は `reserved_at` で集計する。
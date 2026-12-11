# DB 設計: 顧客（Customer）

## モデル定義
- モデルクラス名: `Customer`
- ファイルパス: `models/customer.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `name` | 氏名 | `CharField` | `max_length=50`、`null=False`、必須、50文字以内 | なし | - |
| `phone_number` | 電話番号 | `CharField` | `max_length=20`、`null=False`、`unique=False`、必須、数字とハイフンのみ、数字は10〜11桁、全体20文字以内 | なし | - |
| `allergy` | アレルギー | `CharField` | `max_length=200`、`null=False`、任意（未入力は空文字）、200文字以内 | `''` | - |
| `notes` | 備考 | `TextField` | `null=False`、任意（未入力は空文字）、500文字以内 | `''` | - |

## 定数
- `models/customer.py` に `MAX_NAME_LENGTH = 50` を定義する。
- アレルギー（200）・備考（500）の文字数上限と、電話番号の数字の桁数（10〜11）・全体の文字数上限（20）も名前付き定数で管理する。

## 電話番号の扱い
- 先頭の `0` が落ちないよう、文字列型で保存する。
- 前後の空白を除去し、それ以外は入力のまま保存する（ハイフンの除去・統一はしない）。重複確認を追加する場合は、ハイフンを除いて比較する。
- 家族での固定電話の共用や再登録を考慮し、重複を許容する。

## リレーション
- `Customer` 1 : 多 `Reservation`（`Reservation.customer` が参照、逆参照は `customer.reservations`）

## JOIN・並び順の前提
- JOIN なし
- 並び順: `id` の昇順

## 制約の扱い
- 文字数と電話番号の形式は DB では強制されないため、保存前にアプリ側で確認する。

## 共通ルール
- `class Meta: database = db` を指定する。テーブル名は Peewee デフォルトの `customer`（SQLite の予約語ではない）。
- 追加のインデックスは作成しない。
- `db.create_tables(MODELS, safe=True)` は、既存テーブルのカラム追加・改名・型や制約の変更を反映しない。定義を変更した場合は、ローカルの `my_database.db` を作り直す（登録済みデータは失われるため、削除や退避は作業者が確認してから行う）。
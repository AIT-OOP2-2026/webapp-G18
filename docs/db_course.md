# DB 設計: コース料理（Course）

## モデル定義
- モデルクラス名: `Course`
- ファイルパス: `models/course.py`
- データベース: SQLite（`models/db.py` の `my_database.db`） / ORM: Peewee
- 共通登録先: `models/__init__.py` の `MODELS`

| フィールド名 | 表示名 | Peewee 型 | 制約 | 初期値 | 外部キー |
| --- | --- | --- | --- | --- | --- |
| `id` | ID | `AutoField`（自動） | 主キー | 自動採番 | - |
| `name` | コース名 | `CharField` | `max_length=50`、`null=False`、`unique=False`、必須、50文字以内 | なし | - |
| `category` | 区分 | `CharField` | `max_length=20`、`null=False`、必須、`lunch`（ランチ） / `dinner`（ディナー） / `other`（その他） | なし | - |
| `price_per_person` | 1人あたり料金（円） | `IntegerField` | `null=False`、必須、0〜1,000,000 | `0` | - |
| `description` | 内容メモ | `TextField` | `null=False`、任意（未入力は空文字）、500文字以内 | `''` | - |

- コース名は、ランチ／ディナーでの同名展開や改定があり得るため、重複を許容する。

## 定数
- `models/course.py` に `MAX_NAME_LENGTH = 50` を定義する。
- 料金の下限（0）・上限（1,000,000）と、内容メモの文字数上限（500）も定数で管理する。
- 区分の値（`lunch` / `dinner` / `other`）も同ファイルに定数として定義し、ルートや第11回の集計では import して参照する。

## リレーション
- `Course` 1 : 多 `Reservation`（`Reservation.course` が参照、逆参照は `course.reservations`）

## JOIN・並び順の前提
- JOIN なし
- 並び順: `id` の昇順

## 制約の扱い
- 文字数、区分の選択肢、料金の範囲は、この定義だけでは DB で強制されないため、保存前にアプリ側で確認する。

## 共通ルール
- `class Meta: database = db` を指定する。テーブル名は Peewee デフォルトの `course`（SQLite の予約語ではない）。
- 追加のインデックスは作成しない。
- `db.create_tables(MODELS, safe=True)` は、既存テーブルのカラム追加・改名・型や制約の変更を反映しない。定義を変更した場合は、ローカルの `my_database.db` を作り直す（登録済みデータは失われるため、削除や退避は作業者が確認してから行う）。

## 第11回の集計の前提
- 見込み売上の単価には `Course.price_per_person` を参照する。
- 区分別の集計は `Course.category` で `GROUP BY` する。
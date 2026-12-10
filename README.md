# アプリ名: コース料理 店舗予約管理アプリ

---

## 概要

コース料理を提供する飲食店向けの **店舗予約管理 Web アプリケーション** です。
SQLite（Peewee ORM）と Flask を用いて、**顧客・コース料理・予約** の 3 つのデータ（リレーションあり）について、登録・一覧表示・編集を行います。

- **第10回の開発範囲**: 顧客・コース料理・予約それぞれのデータ登録・一覧表示・編集機能の実装
- **第11回の予定**: トップページをダッシュボード化し、予約件数・見込み売上（コース料金 × 人数）・人気コース・日別推移などの統計情報やグラフを表示する

## チーム役割分担と担当内容

| 役職 | 担当データ / 領域 | 主なフィールド案 | 第10回で行うこと | 想定担当ファイル |
| --- | --- | --- | --- | --- |
| **リーダー**<br>（プロジェクト管理・共通基盤担当） | 全体管理・共通ファイル・トップページ | - | 役割分担と設計確定、開発サポート、PR レビュー・マージ、リポジトリ管理、共通ファイルの統合、トップページ整備 | `models/__init__.py`<br>`routes/__init__.py`<br>`templates/index.html`<br>`static/base-style.css`<br>`README.md` |
| **メンバー 1**<br>（顧客管理担当） | **顧客（`Customer`）** | 氏名、電話番号、アレルギー・備考（任意） | 顧客データのモデル作成、一覧表示・新規登録・編集画面の実装 | `models/customer.py`<br>`routes/customer.py`<br>`templates/customer_{list,add,edit}.html` |
| **メンバー 2**<br>（コース料理管理担当） | **コース料理（`Course`）** | コース名、区分（ランチ/ディナー等）、1人あたり料金、内容メモ | コース料理データのモデル作成、一覧表示・新規登録・編集画面の実装 | `models/course.py`<br>`routes/course.py`<br>`templates/course_{list,add,edit}.html` |
| **メンバー 3**<br>（予約管理担当 / リレーション担当） | **予約（`Reservation`）** | 顧客（外部キー）、コース料理（外部キー）、予約日時、人数、予約状況（予約済/来店済/キャンセル） | 顧客とコースを紐づける予約モデルの作成、一覧表示・新規登録・編集画面の実装 | `models/reservation.py`<br>`routes/reservation.py`<br>`templates/reservation_{list,add,edit}.html` |

### 開発ドキュメント
- チーム共通 AI・Git 開発ルール: [docs/rules.md](docs/rules.md)
- 機能実装用 詳細設計書テンプレート: [docs/template/detail_template.md](docs/template/detail_template.md)

## アピールポイント

（完成後に、アプリケーション動作のサンプル動画または GIF アニメーションとアピールポイントを追記予定）

## 動作条件: require

```bash
python 3.14 or higher

# python lib
Flask==3.1.3
peewee==4.5.3
```

## パッケージの導入

```bash
pip install -r requirements.txt
```

## 使い方: usage

```bash
$ python app.py
# ブラウザで "http://localhost:8080" にアクセス
```

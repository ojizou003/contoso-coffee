# 06_customer_support　カスタマーサポート（非構造・半構造）

問い合わせ本文（日本語の自由記述）と受付日時・チャネル・関連商品・対応状況。2024-01〜2026-10。

全体の説明はリポジトリ直下の README.md、全列の定義は docs/data_dictionary.md を参照してください。

## ファイル

| ファイル | 行数 | サイズ |
|---|---:|---:|
| `06_customer_support/inquiries.csv` | 9,523 | 4.2 MB |
| `06_customer_support/inquiries.jsonl` | 9,523 | 7.3 MB |

### 問い合わせ（`inquiries`）

本文は日本語の自由記述（メール・Web フォーム・電話メモ・チャット・アプリ・SNS・店頭）。本文に改行を含むため CSV は複数行のセルあり（同じ内容の JSON Lines 版 inquiries.jsonl も同梱）。

- ファイル: `06_customer_support/inquiries.csv`
- 行数: 9,523
- 主キー: `inquiry_id`
- 外部キー: customer_id → 01 customers, order_id → 01 orders, product_id → 01 products, store_id → 01 stores, assignee_employee_id → 04 employees, lot_no → 02 production_lots

| 列名 | 型 | 説明 | 例 |
|---|---|---|---|
| `inquiry_id` | 文字列 | 問い合わせ ID | INQ20240101-001 |
| `received_at` | 日時 | 受付日時 | 2024-01-01 12:32:25 |
| `channel` | 文字列 | チャネル（電話 / メール / Webフォーム / チャット / アプリ内 / SNS / 店頭） | Webフォーム |
| `customer_id` | 文字列 | 顧客 ID（特定できた場合） | C004911 |
| `order_id` | 文字列 | 関連する受注 ID | EC240102-00021 |
| `product_id` | 文字列 | 関連する商品 ID | P060 |
| `store_id` | 文字列 | 関連する店舗 ID | S04 |
| `category` | 文字列 | 大分類（担当者が付与。未分類あり） | 商品のお問い合わせ |
| `subcategory` | 文字列 | 小分類（未分類あり） | ギフト・のし |
| `subject` | 文字列 | 件名（メール・Web フォーム・アプリ内はお客様の入力、電話・チャット・店頭は担当者が付けた件名、SNS は「SNS 投稿」） | ギフトの配送について |
| `body` | 文字列 | 本文（自由記述） | 【お問い合わせ種別】商品について 【ご注文番号】 【お問い合わせ内容】 バウムク… |
| `status` | 文字列 | 対応状況 | 完了 |
| `priority` | 文字列 | 優先度 | 低 |
| `assigned_team` | 文字列 | 担当チーム | カスタマーサポート |
| `assignee_employee_id` | 文字列 | 担当者の従業員 ID | E10082 |
| `first_response_at` | 日時 | 初回回答日時 | 2024-01-02 09:05:00 |
| `closed_at` | 日時 | 完了日時 | 2024-01-03 07:38:30 |
| `csat_score` | 整数 | 顧客満足度アンケート（1〜5、回答者のみ） | 4.0 |
| `lot_no` | 文字列 | ロット番号（担当者が入力できた場合） | L240108-D-04 |


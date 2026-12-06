# Contoso Coffee データ分析 学習計画（`dev.ipynb` 活用ガイド）

この計画書は、架空のコーヒー会社 **Contoso Coffee** のマルチドメインデータセット（構造化 5 種 ＋ 非構造・半構造 3 種 ＋ 共通カレンダー）を、[dev.ipynb](dev.ipynb) を使って段階的に分析・習得するためのロードマップです。

> [!TIP]
> このデータセットは全社共通の ID（`store_id` / `site_id`、`product_id`、`customer_id`、`employee_id`、`order_id`、`lot_no` など）でつながっており、**欠損・重複・表記ゆれ・書式違い・業務上の出来事（トラブルや施策変化）** が意図的に仕込まれています。「ただ集計する」だけでなく、**「何が起きたのか」をデータから推理すること** が学習のゴールです。

---

## 全体の学習ロードマップ

| 進捗 | Phase | テーマ | 主な対象データ | 身につくスキル |
|---|---|---|---|---|
| ✅ | **Phase 0** | 環境確認・データ地図の把握 | `data/MANIFEST.csv`, `00_common` | Jupyter 運用、パス設計、データ規模感の把握 |
| 🟡 | **Phase 1** | 小売・EC の基礎 EDA とテーブル結合 | `01_retail_ec`, `00_common` | 複数 CSV 結合、時系列・曜日・店舗/商品分析、品質確認 |
| ⬜ | **Phase 2** | B2B 営業ファネルと人事・勤怠分析 | `03_sales_marketing`, `04_hr_attendance` | ファネル指標（CPA/ROI/転換率）、名寄せ、離職・労務分析 |
| ⬜ | **Phase 3** | 大規模 IoT・エネルギーの時系列分析 | `02_manufacturing_iot`, `05_facility_energy` | 大容量 CSV 最適化、移動平均・異常検知、`merge_asof` |
| ⬜ | **Phase 4** | 非構造・半構造データのクレンジング | `06_customer_support`, `07_excel_reports`, `08_app_logs` | 正規表現・テキスト集計、Excel 帳票統合、JSON スキーマ統一 |
| ⬜ | **Phase 5** | 部門横断「出来事」特定＆外部データ結合 | 全データセット ＋ 気象庁データ等 | 因果の追跡、インパクト試算、再現性あるレポート作成 |

---

## Phase 0: 環境準備とデータの全体像の把握

### ゴール
- [dev.ipynb](dev.ipynb) で安定した分析サイクル（読み込み → 加工 → 可視化 → 考察のメモ）を回せる状態にする。

### やること
1. **ノートブックの整備**
   - [x] [dev.ipynb](dev.ipynb) の 1 セル目を `import pandas as pd` に修正し、動作確認する。
   - [x] 分析が進みセルが長くなったら、Phase ごとにノートブック（例：`notebooks/phase1_retail.ipynb`）を分けるか、Markdown 見出しでセクションを区切る運用を決める。
2. **必要なライブラリの段階的追加**
   - [x] 可視化ライブラリ（`matplotlib`, `seaborn`）を導入し、日本語フォント設定を確認する（`openpyxl` は Phase 4、`duckdb`/`polars` は必要時に導入）。
     ```powershell
     # 可視化（Phase 1〜）
     uv add matplotlib seaborn
     # Excel 帳票の読み込み（Phase 4〜）
     uv add openpyxl
     ```
3. **データカタログの確認**
   - [x] [data/MANIFEST.csv](data/MANIFEST.csv) を読み込み、どのファイルが何行・何 MB あるかを一覧で確認する。
   - [x] [data/00_common/calendar.csv](data/00_common/calendar.csv) を読み込み、期間（`2024-01`〜`2026-12`）・祝日（`is_holiday`）・会計年度（`fiscal_year`, `fiscal_quarter`、4 月始まり）の定義を把握する（列定義は [docs/data_dictionary.md](docs/data_dictionary.md) を参照）。

---

## Phase 1: 小売・EC の基礎 EDA とテーブル結合（`01_retail_ec`）

### ゴール
- `pandas` の基本操作（複数ファイル結合、`merge`、`groupby`、日付処理、欠損・重複確認）を習得し、売上の構造と異常を見つける。

### 対象ファイル
- `data/01_retail_ec/orders/orders_2024.csv` 〜 `2026.csv`（約 49.4 万件）
- `data/01_retail_ec/order_lines/order_lines_2024.csv` 〜 `2026.csv`（約 78.8 万行）
- `stores.csv`（17 行：直営 16 店舗 + EC `W01`）、`products.csv`（77 商品）、`customers.csv`（約 3.2 万人）
- `product_price_history.csv`、`promotions.csv`、`store_closures.csv`、`subscriptions.csv`

### 学習タスク
1. **データ品質チェック（EDA の基本）**
   - [x] `pathlib.Path.glob()` ＋ `pd.concat()` で年別分割された `orders` と `order_lines` を結合する。
   - [x] `info()`, `isna().sum()`, `duplicated().sum()` で欠損や重複の有無、税抜・税込金額列（`subtotal_excl_tax` / `total_incl_tax` 等）の整合性を確認する。
2. **マスタ結合とディメンション分析**
   - [x] `orders` に `stores` と `calendar` を結合し、**店舗別 × 年月別**、**曜日別（平日 vs 土日祝）**、**時間帯別** の売上推移を可視化する。
   - [x] `stores.csv` の `open_date` / `close_date` と `store_closures.csv` を照らし合わせ、開店・閉店・臨時休業が売上にどう表れているか確認する。
3. **商品・価格・販促・定期便の分析**
   - [ ] `order_lines` と `products` を結合し、カテゴリ別売上・粗利（単価 − `unit_cost`）のランキングを作る。
   - [ ] `product_price_history.csv`（価格改定）と `promotions.csv`（販促施策）の前後で、販売数量や売上がどう変化したか比較する。
   - [ ] `subscriptions.csv` で定期便の開始・解約トレンド、主な解約理由を集計する。

---

## Phase 2: B2B 営業ファネルと人事・勤怠分析（`03_sales_marketing`・`04_hr_attendance`）

### ゴール
- 複数段階の業務プロセス（ファネル・リードタイム）の計測、表記ゆれのクレンジング、組織・労務指標の集計ができるようになる。

### 対象ファイル
- `data/03_sales_marketing/`：`campaigns.csv`, `ad_spend_daily.csv`, `leads.csv`, `opportunities.csv`, `opportunity_stage_history.csv`, `b2b_orders.csv`
- `data/04_hr_attendance/`：`departments.csv`, `employees.csv`, `attendance.csv`, `overtime_requests.csv`, `resignations.csv`, `training_courses.csv`, `training_records.csv`

### 学習タスク（営業・マーケティング `03`）
1. **一気通貫のファネル集計**
   - [ ] `campaigns` → `ad_spend_daily` → `leads` → `opportunities` → `b2b_orders` を外部キーでつなぐ。
   - [ ] チャネル別（検索広告・SNS・展示会・ウェビナー等）に **広告費・リード数・CPA・商談化率・受注率・ROI** を算出する（一般消費者の `01/orders` と法人の `03/b2b_orders` は別テーブルである点に注意）。
2. **プロセス指標と実データのクレンジング**
   - [ ] リードの初回接触までの時間（`first_contact_at - created_at`）とステータス（受注 / 失注）の関係を調べる。
   - [ ] `opportunity_stage_history.csv` を使い、どのステージで滞留（`days_in_stage`）や失注が多いかボトルネックを特定する。
   - [ ] `ad_spend_daily.platform_conversions` と CRM の `leads` 件数のズレを確認する。
   - [ ] `leads.company_name` の**表記ゆれ（例：株式会社 / (株) / 全角半角 / スペース）** を文字列正規化して名寄せに挑戦する。

### 学習タスク（人事・勤怠 `04`）
3. **勤怠・残業・離職の把握**
   - [ ] `employees` と `departments` を結合し、部署別・店舗別の在籍人数推移と離職率（`resignations.csv`）を計算する。
   - [ ] `attendance.csv` と `overtime_requests.csv` から月間残業時間の分布を出し、長時間残業や休暇取得状況が退職と関連しているか検証する。
   - [ ] `resignations.csv` の退職面談コメントの傾向をキーワード集計で確認する。

---

## Phase 3: 大規模時系列データ・IoT・エネルギー分析（`02_manufacturing_iot`・`05_facility_energy`）

### ゴール
- 数十万〜数百万行の時系列データをメモリ効率よく扱い、異常検知や時系列結合（as-of join）ができるようになる。

### 対象ファイル
- `data/02_manufacturing_iot/`：`equipment.csv`（8 台）, `sensor_definitions.csv`, `failure_history.csv`, `production_lots.csv`, `sensor_readings/`（2026-05〜10、計 212 万行）
- `data/05_facility_energy/`：`sites.csv`（22 拠点）, `energy_usage_30min/`（計 73 万行）, `hvac_settings_log.csv`

### 学習タスク（製造・IoT `02`）
1. **大容量 CSV の効率的な読み込み**
   - [ ] 全月を一気に読む前に 1 ヶ月分（例：`sensor_readings_2026-05.csv`）でスキーマとサイズを確認し、`usecols` や `dtype` 指定、`category` 型を活用する。
2. **保全指標と異常の予兆**
   - [ ] `failure_history.csv` から設備ごとの故障回数・MTBF（平均故障間隔）・MTTR（平均修復時間）を計算する。
   - [ ] 故障発生日の前後数日間の `sensor_readings` を切り出し、移動平均や標準偏差・しきい値超過から**故障の予兆パターン**が読めるか検証する。
   - [ ] `production_lots.csv` の検査結果・測定値と設備・時期の関係を調べる。

### 学習タスク（施設・エネルギー `05`）
3. **気温・稼働・空調設定との関係分析**
   - [ ] `energy_usage_30min` にある BEMS 外気温と電力・ガス使用量の相関（散布図・回帰）を店舗・工場別に確認する。
   - [ ] `pd.merge_asof()` を用いて、タイムスタンプが一致しない `hvac_settings_log.csv`（空調設定変更ログ）を `energy_usage_30min` に時系列結合し、設定変更による省エネ・消費変化を確かめる。
   - [ ] `01` の `orders` を 30 分単位に集計し、店舗 `store_id` = 拠点 `site_id` で結合して「来店客数 × 電力使用量」を比較する。

---

## Phase 4: 非構造・半構造データのクレンジングと統合（`06`・`07`・`08`）

### ゴール
- CSV 以外の形式（自由記述テキスト、書式が不統一な Excel 帳票、ネスト＆旧スキーマ混在の JSONL）を構造化テーブルへ整形できるようになる。

### 4-A. カスタマーサポート問い合わせ（`06_customer_support`）
- 対象：`inquiries.csv`（複数行セルあり） / `inquiries.jsonl`（同内容 9,523 件）
- やること：
  - [ ] `received_at` から `first_response_at` / `closed_at` までの対応時間を計算し、`csat_score` との関係を調べる。
  - [ ] 正規表現（`re`）を使って `body` 本文中の表記ゆれがある**注文番号（例：`EC...`）やロット番号（例：`L...`）** を抽出・補完する。
  - [ ] キーワード／ルールベースで未分類の `category` を推定し、時期別の急増トピックを特定する。

### 4-B. 書式バラバラの Excel 帳票統合（`07_excel_reports`）
- 対象：8 店舗の日報（`daily_reports/`）・発注書（`purchase_orders/`）、`master/report_stores.csv`, `master/supply_items.csv`
- やること：
  - [ ] 全 8 店舗の代表ファイルを 1 つずつ開き、レイアウトの違いを確認する（1 日 1 ファイル、月 1 ブック日別シート、横持ち表、週報、**那覇店のみ Shift_JIS の CSV**、結合セル、開始行ズレなど）。
  - [ ] 店舗別のパーサー関数を書き、全店舗の日報を 1 つのきれいな縦持ち DataFrame に統合する。
  - [ ] 統合した日報の売上を `01_retail_ec` の POS データ（`orders`）と店舗・日付で突き合わせ、差異がある日・店舗を見つける。
  - [ ] 発注書の品名を `master/supply_items.csv` に名寄せする（表記ゆれ対策）。

### 4-C. アプリ操作ログ（`08_app_logs`）
- 対象：`app_releases.csv`, `events/app_events_2026-09-01.jsonl` 〜 `2026-10-31.jsonl`（61 ファイル・13.6 万イベント）
- やること：
  - [ ] JSON Lines を読み込み、**v5 系（ネスト構造・ISO 8601 時刻）** と **旧アプリ 4.9.3（フラット構造・UNIX エポックミリ秒・`"P001x1,P096x1"` 形式）** の 2 スキーマを 1 つの統一テーブルへ変換する。
  - [ ] 重複イベントや時刻ズレ（`event_timestamp` vs `received_at`）の有無を確認する。
  - [ ] `app_open` → `view_item` → `add_to_cart` → `begin_checkout` → `purchase` のファネル転換率をバージョン別・`traffic_source` 別に比較する。
  - [ ] `purchase` イベントの `order_id`（旧スキーマ `orderNo`）を `01/orders` と結合し、アプリ購入額と受注データを突合する。

---

## Phase 5: 部門横断「出来事」の特定 ＆ 外部データ結合（卒業課題）

### ゴール
- データに仕込まれた複数の業務イベントを**部門をまたいで証拠付きで特定**し、ビジネスインパクトを金額・件数で説明する。

### 挑戦テーマ例（2〜3 個選んで深掘りする）
- [ ] **テーマ 1：製造品質 → 顧客の声 → 売上への連鎖**（`02/production_lots` や `02/failure_history` で異常が起きた期間・ロットを起点に、`06/inquiries` のクレーム増加や対象商品の `01/order_lines` 売上変動を追跡する）
- [ ] **テーマ 2：店舗の運営状態（人・設備・休業）と業績の関係**（`01/stores`・`01/store_closures`・`04/attendance`・`04/resignations`・`05/energy_usage_30min` を店舗単位で統合し、特定店舗で起きた異変を多面的に説明する）
- [ ] **テーマ 3：アプリのリリース・障害と EC 売上の関係**（`08/app_releases` のリリース日ごとに `error` イベント発生率やファネル転換率を追い、`01/orders`（オンライン `W01`）および `06/inquiries`（アプリ関連問い合わせ）への影響を定量化する）
- [ ] **テーマ 4：外部オープンデータとの結合（発展）**（`01/stores.csv`・`05/sites.csv` にある `jma_prec_no` / `jma_block_no` を使い、気象庁「過去の気象データ」を取得して気温・降水量と売上（ホット/アイス比率）や電力消費の関係をモデル化する）

---

## 学習を進める上でのチェックリスト（実データの罠）

データを読む・結合するときは、毎回以下を確認すると実務力がつきます。

- [ ] **文字コード**：基本は UTF-8 だが、`07_excel_reports` の那覇店日報 CSV は `Shift_JIS`（`cp932`）。
- [ ] **日時表現**：CSV は JST（タイムゾーン表記なし）、アプリログ `08` は ISO 8601 と UNIX エポックミリ秒が混在。
- [ ] **金額の単位**：税抜（`excl_tax`）と税込（`incl_tax`）を混同しない。
- [ ] **テーブルの棲み分け**：一般小売/EC（`01/orders`）と法人契約（`03/b2b_orders`）は別テーブル。
- [ ] **ID と表記ゆれ**：`leads.company_name`、`07` の品名、`06` 本文中の注文/ロット番号には表記ゆれ・未入力がある。
- [ ] **主キーの有無**：`sensor_readings` と `08_app_logs` には主キーがなく、`energy_usage_30min` は複合キー（重複や欠損を前提にチェックする）。

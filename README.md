# Zenn × Microsoft Fabric 記事投稿コンテスト ダミーデータ

> バージョン：**v1.0.0**（2026-11-16）　ライセンス：データ・ドキュメントは [CC BY 4.0](LICENSE)、コードは [MIT](LICENSE-CODE)

架空のコーヒー会社 **「Contoso Coffee」** の業務データです。
**構造化データ 5 種 ＋ 非構造・半構造データ 3 種** を、すべて同じ 1 つの会社のデータとして作っています。
そのため、店舗 ID・商品 ID・顧客 ID・従業員 ID・注文番号・ロット番号などで **データ同士をつなげて分析** できます。

- 2〜3 年分の日次〜1 分単位のデータで、季節・曜日・天気による変動や、業務の中で起きたさまざまな「出来事」が含まれています。何が起きたかはデータから探してください。
- 売上・配送・エネルギーなどは、**各地の実際の気象（気象庁の観測値）** をもとに作っています。気象庁のデータと組み合わせた分析ができます。
- 実データらしさのため、欠損・重複・表記ゆれ・入力ミス・書式の違いを意図的に含めています。
- すべて架空のデータです。個人情報は含みません。

## ダウンロード

- ZIP（約 57 MB、展開後 約 380 MB）：https://static.zenn.studio/permanent/contest/microsoft-fabric-2026/contoso-coffee-dummy-data.zip
- コンテストの詳細：[Zenn 記事投稿コンテストのページ](https://zenn.dev/contests/microsoft-fabric-2026)
- ZIP を展開すると `contoso-coffee-dummy-data/` フォルダーができます。中身は下の「フォルダー構成」のとおりです。

## データセット一覧

| # | フォルダ | 種類 | 中身 | 期間 | 規模 | 形式 |
|---|---|---|---|---|---|---|
| 1 | [`01_retail_ec`](data/01_retail_ec/README.md) | 小売・EC | 受注明細／商品／顧客／店舗（＋受注ヘッダ、価格履歴、販促、定期便、休業記録） | 2024-01〜2026-10（34 か月） | 受注 49.4 万件・明細 78.8 万行・会員 3.2 万人・店舗 16 | CSV |
| 2 | [`02_manufacturing_iot`](data/02_manufacturing_iot/README.md) | 製造・IoT | 設備のセンサー値（1 分ごと）／故障の履歴／設備（＋製造ロット） | センサー 2026-05〜10（6 か月）、履歴 2025-01〜 | センサー 212 万行・設備 8 台・ロット 1.3 万 | CSV |
| 3 | [`03_sales_marketing`](data/03_sales_marketing/README.md) | 営業・マーケティング | キャンペーン／広告費／リード／商談／受注（＋商談ステージ履歴） | 2024-11〜2026-10（24 か月） | リード 1.05 万・商談 1,602・受注 444 | CSV |
| 4 | [`04_hr_attendance`](data/04_hr_attendance/README.md) | 人事・勤怠 | 従業員／勤怠／残業（申請）／研修の受講／退職者（＋部署） | 2024-11〜2026-10（24 か月） | 従業員 628 人・勤怠 19.5 万行・退職 201 人 | CSV |
| 5 | [`05_facility_energy`](data/05_facility_energy/README.md) | 施設・エネルギー | 拠点／電力・ガスの使用量（30 分ごと）／空調の設定 | 2024-11〜2026-10（24 か月） | 22 拠点・73 万行・空調ログ 3.1 万件 | CSV |
| 6 | [`06_customer_support`](data/06_customer_support/README.md) | 非構造（テキスト） | 問い合わせ本文／受付日時／チャネル／関連する商品／対応状況 | 2024-01〜2026-10 | 9,523 件 | CSV ＋ JSON Lines |
| 7 | [`07_excel_reports`](data/07_excel_reports/README.md) | 非構造（Excel 帳票） | 店舗ごとに書式が違う日報・発注書／表記ゆれ／結合セル | 日報 2026-10、発注書 2026-09〜10 | 8 店舗・251 ファイル（＋品目マスタ） | xlsx（1 店舗のみ Shift_JIS の CSV） |
| 8 | [`08_app_logs`](data/08_app_logs/README.md) | 半構造（JSON） | 日時／ユーザー ID（匿名）／画面／操作の種類／端末 | 2026-09〜10（2 か月） | 13.6 万イベント（61 ファイル） | JSON Lines |
| - | [`00_common`](data/00_common/README.md) | 共通 | カレンダー（祝日・会計年度） | 2024-01〜2026-12 | 1,096 日 | CSV |

全ファイルの行数・サイズは [`data/MANIFEST.csv`](data/MANIFEST.csv)、全テーブル・全列の定義は [`docs/data_dictionary.md`](docs/data_dictionary.md) にあります。

## 会社の設定

| 項目 | 内容 |
|---|---|
| 会社 | Contoso Coffee（架空）。コーヒー豆の焙煎・販売。本社は東京・渋谷 |
| 直営店 | 16 店舗（札幌〜那覇）。コーヒー豆・焼き菓子・ギフトの専門店で、ドリンクのテイクアウトと小さな客席を併設。期間中に開店・閉店した店舗を含む |
| オンライン | オンラインストア（Web・公式アプリ）と、2024-06 に始めた定期便 |
| 法人事業 | オフィスコーヒーサービスと業務用豆の卸。東京本社・大阪・名古屋・福岡の営業拠点 |
| 工場・物流 | 埼玉県熊谷市の自社工場（焙煎機 2 台・グラインダー・包装機 2 台・オーブン・コンプレッサー・チラー）、千葉の物流センター |
| 出来事 | 季節・曜日・天候による変動、価格や販促の変更、商品の発売・販売終了、店舗の開閉店、設備やシステムのトラブル など。いつ・何が起きたかは書いていません |

## データのつながり

```mermaid
erDiagram
    stores ||--o{ orders : "store_id"
    customers ||--o{ orders : "customer_id"
    orders ||--|{ order_lines : "order_id"
    products ||--o{ order_lines : "product_id"
    products ||--o{ production_lots : "product_id"
    equipment ||--o{ sensor_readings : "equipment_id"
    equipment ||--o{ failure_history : "equipment_id"
    equipment ||--o{ production_lots : "equipment_id"
    orders ||--o{ inquiries : "order_id"
    production_lots ||--o{ inquiries : "lot_no"
    orders ||--o| app_purchase_events : "order_id"
    campaigns ||--o{ leads : "campaign_id"
    leads ||--o| opportunities : "lead_id"
    opportunities ||--o| b2b_orders : "opportunity_id"
    inquiries ||--o| leads : "source_inquiry_id"
    departments ||--o{ employees : "department_id"
    employees ||--o{ attendance : "employee_id"
    sites ||--o{ energy_usage_30min : "site_id"
    sites ||--o{ hvac_settings_log : "site_id"
    stores ||--|| sites : "store_id = site_id"
```

- 01 の `orders`（一般のお客様の受注）と 03 の `b2b_orders`（法人契約の受注）は別のテーブルです。
- 店舗の `store_id`（S01〜S16）は、05 の拠点 `site_id` と同じ値です。
- 従業員 ID は、故障対応の担当者（02）、商談・リードの担当者（03）、問い合わせの担当者（06）にも使われています。
- 問い合わせ本文や Excel 帳票の中には、注文番号・ロット番号・店舗名・商品名が **自由記述（表記ゆれあり）** で登場します。

## 共通の仕様

| 項目 | 仕様 |
|---|---|
| 文字コード・改行 | UTF-8（BOM なし）、LF。※07 の那覇店の CSV だけは Shift_JIS（帳票の課題として意図的） |
| 日時 | 日本時間（JST）。CSV はタイムゾーン表記なしの `YYYY-MM-DD HH:MM:SS`。08 のアプリログは ISO 8601（タイムゾーンつき）または UNIX エポックミリ秒。Spark での扱いは [`docs/fabric_quickstart.md`](docs/fabric_quickstart.md) を参照 |
| 金額 | 円。税抜・税込は列名で区別（例：`subtotal_excl_tax`、`total_incl_tax`） |
| 列名 | 英語のスネークケース（Fabric のテーブル、SQL、GraphQL で扱いやすいように）。日本語の説明はデータ辞書に記載 |
| 主キー | ほとんどのテーブルに主キー列あり。センサー値（`sensor_readings`）とアプリログには主キーがなく、電力・ガス（`energy_usage_30min`）は複合キー。API for GraphQL で公開する手順は [`docs/fabric_quickstart.md`](docs/fabric_quickstart.md) の 7 章 |
| ファイルの分割 | 大きいテーブルは年・月ごとに分割し、テーブルごとのフォルダ（例：`orders/`）に入れています。レイクハウスの「テーブルに読み込む」でフォルダごと 1 テーブルにできます |

## 気象データ・家計調査と組み合わせる

- 店舗・拠点には最寄りの **気象庁の観測所**（地点名・府県番号 `prec_no`・地点番号 `block_no`）を付けています。
- 売上・配送・エネルギー・設備などのデータは、その地点の **実際の気象（気象庁の観測値）** をもとに作っています。気象庁の「過去の気象データ・ダウンロード」で取得したデータと結合して、天気との関係を分析できます。
- 店舗の所在地（都道府県・市区町村）、会員の居住都道府県、商品カテゴリ（コーヒー豆・菓子など）があるので、総務省統計局の **家計調査**（都道府県庁所在市別の品目別支出）との比較もできます。

## Fabric での使い方

- 取り込み手順（試用版）：[`docs/fabric_quickstart.md`](docs/fabric_quickstart.md)
- お題・分析アイデアの例：[`docs/analysis_ideas.md`](docs/analysis_ideas.md)

試用版の容量では、Copilot、データ エージェント、AI 関数などの AI 機能は使えません。非構造データは、ノートブックでの取り込み・加工（テキスト集計・形態素解析など）を基本とし、AI での分析は参加者自身の Azure OpenAI（Microsoft Foundry）と組み合わせる任意の発展としています。
**Fabric の試用版は 60 日で終了します。** 記事に必要な手順・コード・スクリーンショットは、作業しながら手元に残してください。

## フォルダー構成

```
contoso-coffee-dummy-data/
├─ README.md                 … このファイル
├─ LICENSE                   … データ・ドキュメントのライセンス（CC BY 4.0）
├─ LICENSE-CODE              … コード（tools/）のライセンス（MIT）
├─ data/                     … データ本体
│   ├─ MANIFEST.csv          … 全ファイルの行数・サイズ
│   └─ 00_common/ … 08_app_logs/   … 各データセット（それぞれ README.md つき）
├─ docs/
│   ├─ data_dictionary.md    … 全テーブル・全列の定義（自動生成）
│   ├─ fabric_quickstart.md  … Fabric（試用版）での取り込み手順
│   └─ analysis_ideas.md     … お題・分析アイデアの例
└─ tools/
    └─ replay_sensor_to_eventstream.py … センサー値をイベントストリームに流すスクリプト
```

## ライセンスとクレジット

- **データ（`data/`）とドキュメント（`README.md`、`docs/`）**：[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)。記事・スライド・アプリなどに、グラフやデータの一部を掲載・改変して利用できます（商用利用を含む）。
- **コード（`tools/`）**：[MIT License](LICENSE-CODE)。
- 利用するときは、次のようなクレジットを記載してください。

  > 出典：Zenn × Microsoft Fabric 記事投稿コンテスト ダミーデータ（日本マイクロソフト株式会社）, CC BY 4.0

- 気象に関するデータは、気象庁「過去の気象データ」の観測値をもとに加工して作成しています（出典：気象庁ホームページ https://www.data.jma.go.jp/stats/etrn/index.php ）。このデータセットの数値は架空の業務データであり、気象庁の観測値そのものではありません。

## 注意事項

- **すべて架空のデータです。** 会社・店舗・人物・取引先・メーカー・競合の名前は実在のものとは関係ありません（Contoso、Fabrikam、Northwind、Tailspin、Woodgrove、Litware は Microsoft のサンプルで使われる架空の名前です）。
- 個人情報は含みません。従業員の氏名はランダムな組み合わせです。顧客は ID・性別・生まれ年・都道府県のみで、氏名・住所・連絡先はありません。
- データは現状のまま提供され、内容の正確性や特定の目的への適合性は保証しません。

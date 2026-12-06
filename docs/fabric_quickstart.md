# Microsoft Fabric（試用版）での取り込み手順

Fabric の試用版（トライアル）容量で、このダミーデータを使い始めるまでの手順をまとめます。
試用版では Data Factory・Data Engineering（ノートブック／Spark）・Data Warehouse・Real-Time Intelligence・Power BI など Fabric の主なワークロードを使えます。
**Copilot、データ エージェント、AI 関数などの AI 機能は試用版では使えない**点に注意してください（[Fabric 試用版](https://learn.microsoft.com/ja-jp/fabric/fundamentals/fabric-trial)）。

> 画面の表示名は 2026 年 11 月時点のものです。Fabric は頻繁に更新されるため、名前や位置が変わっている場合があります。

## 0. はじめに：試用版は 60 日で終了します

- Fabric の試用版の期間は **60 日** です。終了すると試用版の容量のワークスペースは Pro に切り替わり、Power BI 以外のアイテム（レイクハウス、ノートブック、イベントハウスなど）は使えなくなります。OneLake のデータは終了後 7 日間だけ保持されます（有料の容量に割り当てると再開できます）。
- **記事の執筆に必要な手順・コード・スクリーンショットは、作業しながら手元に残してください。** ノートブックは［エクスポート］で `.ipynb` として保存でき、コードは GitHub などにも置けます。
- 試用版の終了後に審査員や読者が手順をたどれるよう、記事には「どのファイルを、どの機能で、どう処理したか」を書いておくと再現しやすくなります。

## 1. ワークスペースとレイクハウスを作る

1. 試用版の容量を割り当てたワークスペースを作成します。
2. ワークスペースで **［新しい項目］→［レイクハウス］** を作成します（例：`contoso_lh`）。

## 2. ファイルをアップロードする

1. ZIP を展開し、`data` フォルダーの中身を用意します。
2. レイクハウスのエクスプローラーで **Files** の「…」→ **［アップロード］→［フォルダーのアップロード］** を選び、`01_retail_ec` などのフォルダーを丸ごとアップロードします。
   - フォルダーを丸ごとアップロードするときは「フォルダーのアップロード」を使います（「ファイルのアップロード」ではフォルダーを選べません）。
   - OneLake ファイル エクスプローラー（Windows アプリ）を使うと、エクスプローラーからドラッグ＆ドロップでコピーできます。

## 3. CSV をテーブルにする（ノーコード：テーブルに読み込む）

Files 上の CSV ファイル、またはフォルダーの「…」から **［テーブルに読み込む］** を選びます（[Load to Delta Lake tables](https://learn.microsoft.com/ja-jp/fabric/data-engineering/load-to-tables)）。

- **［列ヘッダー］（Use header for column names）のチェックをオンにしてください。** このデータの CSV はすべて 1 行目が列名です。オフのままだと 1 行目がデータとして読み込まれ、列名が `_c0`、`_c1`… になります。
- 区切り記号は「,」（カンマ）のままで構いません。
- テーブル名は英小文字・数字・アンダースコアのみ使えます（例：`orders`）。
- **年や月で分割したテーブルはフォルダーごと 1 テーブルにできます。** 次のフォルダーは、フォルダーの「…」→［テーブルに読み込む］→ ファイルの種類「CSV」で 1 つのテーブルになります。
  - `01_retail_ec/orders/` → `orders`
  - `01_retail_ec/order_lines/` → `order_lines`
  - `02_manufacturing_iot/sensor_readings/` → `sensor_readings`
  - `05_facility_energy/energy_usage_30min/` → `energy_usage_30min`
- **テーブル名の重複に注意してください。** 同じ名前のテーブルに読み込むと、読み込みモードによって上書きまたは追加されます。たとえば 01 の受注（`orders/`）と 03 の法人受注（`b2b_orders.csv`）は別のテーブルです。ファイル名と同じテーブル名にしておくと安全です。
- 「テーブルに読み込む」では列の型を指定できません（型は自動で判定されます）。型をきちんと決めたい場合は、ノートブックで読み込んでください。

次のファイルは「テーブルに読み込む」では正しく取り込めないため、**ノートブックで読み込みます**（4 章）。

| ファイル | 理由 |
|---|---|
| `07_excel_reports/` の Excel ファイル（.xlsx） | 「テーブルに読み込む」が対応しているのは CSV と Parquet のみ |
| `07_excel_reports/daily_reports/S16_naha/` の CSV | 文字コードが **Shift_JIS**（ほかの CSV は UTF-8） |
| `06_customer_support/inquiries.csv` | 本文に改行を含むため、行が崩れることがある（同じ内容の `inquiries.jsonl` を使う） |
| `08_app_logs/events/` の JSON Lines | JSON は対象外 |

## 4. ノートブックで読み込む（PySpark）

レイクハウスを既定のレイクハウスとして追加したノートブックで実行します。

### 日時とタイムゾーンの扱い

- CSV の日時は **日本時間（JST）の値をタイムゾーン表記なし**（`2026-05-11 09:00:00`）で書いています。
- Spark の `timestamp` 型は「セッションのタイムゾーンで解釈した時刻」です。**ノートブックの先頭でセッションのタイムゾーンを UTC に固定**しておくと、CSV の `09:00:00` がそのまま `09:00:00` として保存され、SQL 分析エンドポイントや Power BI でも日本時間の値のまま表示されます。
- アプリログ（08）の `event_timestamp` などはタイムゾーンつき（ISO 8601）です。そのまま `to_timestamp` すると UTC に変換されて 9 時間ずれて見えるため、`from_utc_timestamp(..., "Asia/Tokyo")` で日本時間の値にそろえます（下の例）。
- `TIMESTAMP_NTZ` 型（タイムゾーンなしの timestamp）は SQL 分析エンドポイントで列として表示されないため、使わないでください（[データ型](https://learn.microsoft.com/fabric/data-warehouse/data-types)）。

```python
spark.conf.set("spark.sql.session.timeZone", "UTC")   # CSV の日本時間をそのままの値で扱う
print(spark.conf.get("spark.sql.session.timeZone"))
```

### CSV（年ごとに分割されたフォルダーもまとめて読める）

```python
from pyspark.sql import functions as F

orders = (spark.read.option("header", True).option("inferSchema", True)
          .csv("Files/01_retail_ec/orders/"))
orders.write.mode("overwrite").saveAsTable("orders")

b2b = (spark.read.option("header", True).option("inferSchema", True)
       .csv("Files/03_sales_marketing/b2b_orders.csv"))
b2b.write.mode("overwrite").saveAsTable("b2b_orders")      # 01 の orders とは別のテーブル名にする

# 問い合わせ（本文に改行あり）は JSON Lines 版が扱いやすい
inq = spark.read.json("Files/06_customer_support/inquiries.jsonl")
inq = inq.withColumn("received_at", F.to_timestamp("received_at"))
inq.write.mode("overwrite").saveAsTable("inquiries")

# CSV 版を読む場合は multiLine と escape を指定
inq_csv = (spark.read.option("header", True).option("multiLine", True).option("escape", '"')
           .csv("Files/06_customer_support/inquiries.csv"))
```

### アプリの操作ログ（JSON Lines、スキーマが 2 種類）

```python
raw = spark.read.json("Files/08_app_logs/events/")

# 新しいアプリ（v5 系、ネストあり）。タイムゾーンつきの時刻を日本時間の値にそろえる
v5 = (raw.where(F.col("schema_version") == "5")
      .select("event_id", "event_name",
              F.from_utc_timestamp(F.to_timestamp("event_timestamp"), "Asia/Tokyo").alias("event_ts_jst"),
              F.from_utc_timestamp(F.to_timestamp("received_at"), "Asia/Tokyo").alias("received_ts_jst"),
              F.col("user.anonymous_id").alias("anonymous_id"),
              F.col("session.session_id").alias("session_id"),
              F.col("device.platform").alias("platform"),
              F.col("device.app_version").alias("app_version"),
              F.col("params.product_id").alias("product_id"),
              F.col("params.order_id").alias("order_id")))

# 旧アプリ（4.9.3、フラット・UNIX エポックミリ秒）
legacy = (raw.where(F.col("eventId").isNotNull())
          .select(F.col("eventId").alias("event_id"), F.col("name").alias("event_name"),
                  F.from_utc_timestamp(F.expr("timestamp_millis(ts)"), "Asia/Tokyo").alias("event_ts_jst"),
                  F.col("uid").alias("anonymous_id"), F.col("sid").alias("session_id"),
                  F.col("itemId").alias("product_id"), F.col("orderNo").alias("order_id")))

# 購入イベントの商品明細（配列）を展開
items = (raw.where(F.col("event_name") == "purchase")
         .select(F.col("params.order_id").alias("order_id"), F.explode("params.items").alias("it"))
         .select("order_id", "it.product_id", "it.quantity", "it.price"))
```

実際のログと同様に、データには欠けや重複、書き方の違いが含まれる可能性があります。変換後に件数・null・値の範囲を確認してから分析してください。

### Excel 帳票と Shift_JIS の CSV（pandas）

Excel ファイルと那覇店の Shift_JIS の CSV は pandas で読み込み、Spark のデータフレームに変換してテーブルに保存します。

```python
import glob
import pandas as pd

# 既定のレイクハウスは /lakehouse/default/ にマウントされます
base = "/lakehouse/default/Files/07_excel_reports"

# Excel：店舗ごとに書式が違うため、まず中身を確認してからセル位置や見出しを決める
for path in sorted(glob.glob(f"{base}/daily_reports/S01_sapporo/*.xlsx"))[:1]:
    df = pd.read_excel(path, header=None)   # header=None でシートをそのまま読み、表示して確認する
    display(df.head(30))

# 那覇店の CSV は Shift_JIS（Python では cp932 を指定）
naha = pd.read_csv(glob.glob(f"{base}/daily_reports/S16_naha/*.csv")[0], encoding="cp932", dtype=str)
display(naha.head())

# 整えたデータをテーブルに保存する例（列名は英数字とアンダースコアにそろえておく）
# spark.createDataFrame(tidy_df).write.mode("overwrite").saveAsTable("daily_reports")
```

`openpyxl` が見つからない場合はノートブックの先頭で `%pip install openpyxl` を実行してください。
店舗ごとのファイル構成は `data/07_excel_reports/README.md` を参照してください。

## 5. リアルタイム処理（Real-Time Intelligence）

### イベントハウスにセンサー値を取り込む（ファイルから）

1. ワークスペースで **［新しい項目］→［イベントハウス］** を作成します（KQL データベースが自動で作られます）。
2. KQL データベースの **［データの取得］** から、`sensor_readings_2026-05.csv` などを取り込みます（ローカル ファイルまたは OneLake）。

### イベントストリームでストリーミングとして流す（任意）

`tools/replay_sensor_to_eventstream.py` で、1 分値を「いま発生しているデータ」のようにイベントストリームのカスタム エンドポイントへ送れます（[カスタム エンドポイント](https://learn.microsoft.com/ja-jp/fabric/real-time-intelligence/event-streams/add-source-custom-app)）。

**① イベントストリームとカスタム エンドポイントを作る**

1. ワークスペースで **［新しい項目］→［イベントストリーム］** を作成します。
2. 開始画面で **［カスタム エンドポイントを使用する］**（または、リボンの **［ソースの追加］→［カスタム エンドポイント］**）を選び、ソース名を入力して **［追加］** します。
3. リボンの **［発行］** を選びます。発行するまで接続文字列は表示されません。

**② 接続文字列を取得する**

1. ライブ ビューでカスタム エンドポイントのソースを選び、下の **［詳細］** ペインを開きます。
2. **［イベント ハブ］** タブ →［SAS キー認証］を選び、**［接続文字列 - 主キー］** をコピーします（`EntityPath=` を含む文字列）。
3. 接続文字列にはアクセス キーが含まれます。**記事のスクリーンショットではマスクし、GitHub などに公開しないでください。**

**③ 宛先（イベントハウス）を設定する**

1. 編集モードで **［宛先の追加］→［イベントハウス］** を選び、データ インジェスト モードは **［直接インジェスト］** を選びます。
2. 宛先名・ワークスペース・イベントハウス（KQL データベース）を選んで **［保存］**、リボンの **［発行］** を選びます。
3. ライブ ビューで宛先の **［構成］** を選ぶと「データの取得」画面が開きます。**［新しいテーブル］** に名前（例：`sensor_stream`）を入力し、データ接続名を確認して **［次へ］**。
4. ［データの検査］で形式が **JSON** になっていることを確認して **［完了］** します。検査にはサンプルのイベントが必要なため、先に下のスクリプトを少しだけ（`--limit 5` など）実行しておくとスムーズです。

**④ スクリプトでデータを送る**

```powershell
pip install pandas azure-eventhub
# ②でコピーした接続文字列（PowerShell の例。macOS / Linux は export を使う）
$env:EVENTSTREAM_CONNECTION_STRING = "Endpoint=sb://...;SharedAccessKeyName=...;SharedAccessKey=...;EntityPath=..."
python tools/replay_sensor_to_eventstream.py `
  --file data/02_manufacturing_iot/sensor_readings/sensor_readings_2026-05.csv `
  --start "2026-05-11 06:00" --speed 60 --retime
```

- `--speed 60` は「データの 1 分を 1 秒で送る」速さです。`--dry-run` を付けると送信せずに内容を表示します（Azure のリソースなしで確認できます）。
- `--retime` を付けると、`timestamp` を現在時刻（タイムゾーンつき）に置き換えて送ります（元の時刻は `source_timestamp`）。イベントハウスは UTC で保存するため、日本時間で表示するには KQL で `datetime_utc_to_local(timestamp, "Asia/Tokyo")` を使います。

### KQL の例（設備ごとの異常検知）

```kusto
sensor_readings
| where status == "RUN"
| make-series vib = avg(vibration_mm_s) default = real(null) on timestamp step 1h by equipment_id
| extend vib = series_fill_linear(vib)
| extend (anomalies, score, baseline) = series_decompose_anomalies(vib, 2.5)
| render anomalychart with (anomalycolumns = anomalies)
```

## 6. Power BI でレポートを作る

レイクハウスのテーブルからセマンティック モデルを作成し（Direct Lake）、リレーションシップを設定してレポートを作ります。
主なリレーションシップは README の ER 図と `docs/data_dictionary.md` の「外部キー」を参照してください。

## 7. 自作の画面から Fabric のデータを読む

| 方法 | ポイント |
|---|---|
| SQL 分析エンドポイント／ウェアハウス | SQL 接続文字列（TDS、TCP 1433）で接続します。認証は Microsoft Entra ID（ユーザーまたはサービス プリンシパル）のみで、SQL 認証には対応していません（[接続](https://learn.microsoft.com/ja-jp/fabric/data-warehouse/connectivity)）。 |
| API for GraphQL | レイクハウス（SQL 分析エンドポイント経由）やウェアハウスのテーブル・ビューを公開できます。**公開するテーブル・ビューには主キーが必要**です（[API for GraphQL](https://learn.microsoft.com/ja-jp/fabric/data-engineering/api-graphql-overview)）。SQL 分析エンドポイント経由のデータは読み取りのみです。 |
| OneLake から CSV を書き出す | 加工済みのテーブルを CSV に書き出し、自作の画面で読み込みます。 |

### 主キーの有無

ほとんどのテーブルには主キー列があります（`docs/data_dictionary.md` の「主キー」）。次のデータは例外です。

| データ | 主キー | API for GraphQL で公開するには |
|---|---|---|
| `sensor_readings`（02） | なし（`equipment_id` + `timestamp` が論理キー） | キー列を追加したテーブルを作る |
| アプリの操作ログ（08） | なし（`event_id` がイベントの ID） | 重複がないことを確かめたテーブルを作る |
| `energy_usage_30min`（05） | `site_id` + `timestamp` の複合キー | 1 列のキー列を追加したテーブルを作る |

### 主キーを設定して公開する手順

1. **キー列が一意なテーブルを作る（ノートブック）**。主キー制約は一意性をチェックしない（NOT ENFORCED）ため、重複がないことを自分で確かめます。

```python
from pyspark.sql import functions as F

sr = spark.read.table("sensor_readings")
keyed = (sr.dropDuplicates(["equipment_id", "timestamp"])
           .withColumn("reading_key", F.concat_ws("|", "equipment_id", F.date_format("timestamp", "yyyy-MM-dd HH:mm"))))
assert keyed.groupBy("reading_key").count().where("count > 1").count() == 0   # キーが一意か確認
keyed.write.mode("overwrite").saveAsTable("sensor_readings_keyed")

# アプリログは event_id、電力・ガスは site_id + timestamp で同じようにキー列を用意する
```

2. **SQL 分析エンドポイントで主キー制約を付ける**。レイクハウスの画面右上で［SQL 分析エンドポイント］に切り替え、［新しい SQL クエリ］で実行します（[主キー・外部キー・一意キー](https://learn.microsoft.com/fabric/data-warehouse/table-constraints)。`NONCLUSTERED` と `NOT ENFORCED` が必須）。

```sql
ALTER TABLE dbo.sensor_readings_keyed
  ADD CONSTRAINT pk_sensor_readings_keyed PRIMARY KEY NONCLUSTERED (reading_key) NOT ENFORCED;

-- 主キー列がもともとあるテーブルも、GraphQL で公開するなら同様に制約を付ける
ALTER TABLE dbo.stores ADD CONSTRAINT pk_stores PRIMARY KEY NONCLUSTERED (store_id) NOT ENFORCED;
```

3. ワークスペースで **［新しい項目］→［API for GraphQL］** を作成し、データ ソースにレイクハウス（の SQL 分析エンドポイント）を選んで、主キーを付けたテーブルを選択します。
4. ノートブックでテーブルを作り直した（上書きした）ときは、手順 2 の主キーの設定をもう一度実行してください。

## 8. 非構造データと AI

試用版では AI 関数を使えないため、問い合わせ本文などの非構造データは次のように扱います。

- **AI を使わない処理**：ノートブックでテキスト集計、形態素解析（例：`%pip install janome`）、正規表現での注文番号・ロット番号の抽出、Excel・JSON の取り込みと整形。
- **Fabric の外部の AI サービスと組み合わせる（任意）**：参加者自身の Azure サブスクリプションで Microsoft Foundry（Azure OpenAI）のモデルをデプロイし、ノートブックから Python の `openai` ライブラリで呼び出して要約・分類・抽出を行い、結果をレイクハウスに書き戻します（[Responses API](https://learn.microsoft.com/ja-jp/azure/foundry/openai/how-to/responses)）。Azure 側の利用料は参加者の負担です。API キーなどの秘密情報はノートブックや記事に直接書かないでください。

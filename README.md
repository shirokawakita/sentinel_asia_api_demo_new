# sentinel_asia_api_demo

Sentinel Asia の EOR（Emergency Observation Request）情報を取得する **Sentinel Asia EOR API** のデモ用 Web ビューアです。
国と期間を指定して EOR イベントを検索し、各イベントに紐づく GIS データ（KMZ / ZIP / SHP など）や画像プロダクトを一覧・ダウンロードできます。

## API エンドポイント

| 項目 | URL |
|---|---|
| API ベース URL | https://api.sentinel-asia.org |
| API ドキュメント（Swagger UI） | https://api.sentinel-asia.org/docs |
| OpenAPI 仕様 | https://api.sentinel-asia.org/openapi.json |

> 旧 URL `https://reder-test-o5k8.onrender.com` から移行しました。

### 主なエンドポイント

| メソッド | パス | 説明 | 主なパラメータ |
|---|---|---|---|
| GET | `/get_countries` | 対象国リスト（`name`, `iso3`） | なし |
| GET | `/get_events` | EOR イベント一覧 | `countryiso3s`（カンマ区切りの ISO3）, `start_date`, `end_date`（`YYYYMMDD` または `YYYY-MM-DD`） |
| GET | `/get_products` | EOR 詳細ページのプロダクト一覧 | `url`（EOR 詳細ページの URL、必須） |
| GET | `/get_metadata` | サービスの説明・ライセンス・手法・注意事項 | なし |

### 使用例

```bash
# 国リスト
curl "https://api.sentinel-asia.org/get_countries"

# 日本の 2024年1〜2月の EOR イベント
curl "https://api.sentinel-asia.org/get_events?countryiso3s=JPN&start_date=20240101&end_date=20240301"

# 複数国をまとめて検索
curl "https://api.sentinel-asia.org/get_events?countryiso3s=PHL,IDN&start_date=2024-01-01"

# EOR 詳細ページからプロダクトを取得
curl "https://api.sentinel-asia.org/get_products?url=https://sentinel-asia.org/EO/2024/article20240101JP.html"

# メタデータ（ライセンス等）
curl "https://api.sentinel-asia.org/get_metadata"
```

### `/get_events` のレスポンス例（構造を示すための例。値は一部省略・簡略化）

```json
[
  {
    "name": "Earthquake in Japan",
    "disaster_type": "Earthquake",
    "country": "Japan",
    "country_iso3": "JPN",
    "occurrence_date": "2024-01-01",
    "sa_activation_date": "2024-01-02",
    "requester": "Asian Disaster Reduction Center",
    "escalation_to_charter": "...",
    "glide_number": "EQ-2024-000001-JPN",
    "url": "https://sentinel-asia.org/EO/2024/article20240101JP.html",
    "files": [
      {
        "name": "EOS-RS Damage Proxy Map ...",
        "description": null,
        "url": "https://sentinel-asia.org/EO/2024/.../xxx.kmz",
        "file_type": "kmz"
      }
    ]
  }
]
```

各フィールドの正確な定義は [API ドキュメント](https://api.sentinel-asia.org/docs) を参照してください。

## デモビューア（index.html）

### 使い方

1. `index.html` をブラウザで開く（GitHub Pages などで公開しても動作します）
2. 国を選択し、開始日・終了日を指定して「検索」
3. 各イベントの概要（発生日、SA 発動日、災害種別、要請者、GLIDE 番号、Charter 発動）と、ファイル一覧が表示されます
4. 「GISデータのみ表示」のチェックを外すと、PNG / JPG などの画像プロダクトも含めて全ファイルを表示します
5. ファイル名のリンク、または「ダウンロード」ボタンで取得できます

ローカルで簡易サーバーを立てる場合:

```bash
python3 -m http.server 8000
# → http://localhost:8000/ を開く
```

### 設定

API の URL は `index.html` 内の定数で指定しています。

```js
const API_BASE = 'https://api.sentinel-asia.org';
```

### 今回の変更点

- API のベース URL を `https://api.sentinel-asia.org` に変更
- 新 API のレスポンス形式（`files` 配列: `name` / `url` / `file_type`）に対応（旧形式 `products` にもフォールバック）
- `file_type` を使ってファイル種別を判定（KMZ / KML / ZIP / SHP 関連 / TIF / GeoJSON を GIS データとして扱う）
- 「GISデータのみ表示」の切替を追加（オフにすると画像を含む全ファイルを表示）
- SA 発動日、Charter 発動、国 ISO3 の表示を追加
- 検索件数の表示、発生日の新しい順での並び替え、国リストのアルファベット順ソート
- HTML エスケープ処理を追加し、ダウンロードボタンをイベント委譲方式に変更
- CORS などでブラウザから直接ダウンロードできない場合は、新しいタブでファイルを開くように変更

## 注意事項

- データの出典は [Sentinel Asia](https://sentinel-asia.org/) です。利用条件は `/get_metadata` の `licence` を確認してください。
- ファイルは sentinel-asia.org 上で配信されています。サーバー側の CORS 設定によっては「ダウンロード」ボタンがファイルを新しいタブで開く動作になります。

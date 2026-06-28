# データソース一覧

この指南書で使用・紹介したデータソースの一覧です。すべて無料で利用できます。

---

## 日本のデータ

### 国土数値情報（国土交通省）

**URL：** https://nlftp.mlit.go.jp/ksj/

日本の地理データを無料で配布している国土交通省のポータルサイトです。

| データ名 | コード | 内容 |
|---|---|---|
| 行政区域 | N03 | 都道府県・市区町村のポリゴン |
| 鉄道 | N02 | 鉄道路線・駅のデータ |
| 道路 | N01 | 道路ネットワーク |
| 河川 | W05 | 河川・湖沼 |
| 土地利用細分メッシュ | L03 | 土地利用分類（100mメッシュ） |
| 人口集中地区 | A16 | DID（人口集中地区）のポリゴン |
| 離島振興対策実施地域 | A30 | 離島の指定区域 |
| 標高・傾斜度3次メッシュ | G04 | 標高・傾斜のメッシュデータ |

**ライセンス：** [国土数値情報利用約款](https://nlftp.mlit.go.jp/ksj/other/agreement.html)（出典明記で利用可）

---

### e-Stat（総務省統計局）

**URL：** https://www.e-stat.go.jp/

政府統計の総合窓口。国勢調査・住民基本台帳など多様な統計データを配布しています。

| データ名 | 内容 |
|---|---|
| 国勢調査（2020年） | 人口・世帯・年齢別人口など市区町村単位 |
| 住民基本台帳人口移動報告 | 転入・転出の動向 |
| 経済センサス | 事業所・企業の分布 |

**ライセンス：** [統計法](https://www.e-stat.go.jp/terms-of-use)（出典明記で利用可）

---

### 国土地理院

**URL：** https://www.gsi.go.jp/

| データ・サービス | URL | 内容 |
|---|---|---|
| 地理院タイル | https://maps.gsi.go.jp/development/ichiran.html | 標準地図・淡色地図・標高タイルなど |
| 基盤地図情報 | https://www.gsi.go.jp/kiban/ | 建物・道路・水域などの精密データ |
| 数値標高モデル（DEM） | https://fgd.gsi.go.jp/ | 5m・10mメッシュの標高データ |

---

## 世界のデータ

### Natural Earth

**URL：** https://www.naturalearthdata.com/

世界の国境・海岸線・河川・都市などのデータを無料で配布しています。

| データ | スケール | 内容 |
|---|---|---|
| Admin 0 Countries | 1:10m / 1:50m / 1:110m | 国境ポリゴン |
| Admin 1 States | 1:10m / 1:50m | 州・都道府県レベルの境界 |
| Populated Places | 1:10m | 都市の点データ |
| Rivers + Lakes | 1:10m | 河川・湖 |

**ライセンス：** パブリックドメイン（出典表記不要だが推奨）

---

### OpenStreetMap

**URL：** https://www.openstreetmap.org/

ボランティアが作成した世界地図。道路・建物・施設など詳細なデータがあります。

Pythonからは `osmnx` ライブラリで取得できます。

```python
import osmnx as ox

# 東京都千代田区の道路ネットワークを取得
G = ox.graph_from_place("Chiyoda, Tokyo, Japan", network_type="drive")
ox.plot_graph(G)
```

**ライセンス：** ODbL（Open Database License）。出典明記と派生データの同ライセンスでの公開が必要。

---

## 衛星・リモートセンシングデータ

| データ | 取得先 | 内容 | 解像度 |
|---|---|---|---|
| Landsat | [USGS Earth Explorer](https://earthexplorer.usgs.gov/) | 光学・熱赤外 | 30m |
| Sentinel-2 | [Copernicus Data Space](https://dataspace.copernicus.eu/) | 光学 | 10m |
| SRTM | [USGS](https://earthexplorer.usgs.gov/) | 標高（世界） | 30m |

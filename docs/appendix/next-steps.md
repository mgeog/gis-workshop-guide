# 次のステップ

この指南書を修了したら、次に何を学ぶかの指針を示します。

---

## 空間解析に進む

地図を「作る」から「分析する」へ。

**PostGIS（空間データベース）**

大量のGISデータをデータベースで管理し、SQLで空間クエリを実行できます。「半径1km以内の施設を検索する」「2つのポリゴンが重なっている面積を計算する」などの操作が高速に処理できます。

**PySAL（空間統計）**

Pythonの空間統計ライブラリ。空間的自己相関（ある地域の値が周辺地域と似ている度合い）・ホットスポット分析・空間回帰分析などを行えます。

```python
from libpysal.weights import Queen
from esda.moran import Moran

# 空間的自己相関（モランI統計量）の計算例
w = Queen.from_dataframe(gdf)
moran = Moran(gdf["人口密度"], w)
print(f"Moran's I = {moran.I:.4f}, p = {moran.p_sim:.4f}")
```

**osmnx（ネットワーク解析）**

OpenStreetMapの道路ネットワークを使った経路探索・等時間圏分析ができます。「駅から徒歩15分圏内」の可視化などに使います。

---

## リモートセンシングに進む

衛星画像・航空写真を扱う技術です。

**rasterio / xarray**

ラスタデータ（標高・衛星画像）をPythonで扱うライブラリ。NDVI（植生指数）の計算・変化検出などに使います。

**Google Earth Engine**

Googleが提供するクラウドベースの地球観測データ解析プラットフォーム。数十年分の衛星画像を無料で解析できます。Pythonから `earthengine-api` で操作可能。

---

## 高度な可視化に進む

**kepler.gl**

大規模な地理データをブラウザ上で高速に可視化できるツール。Uber社が開発したオープンソースです。

**deck.gl / PyDeck**

高性能な3Dマップ可視化ライブラリ。人の流れ・交通量の可視化に向いています。

```python
import pydeck as pdk

# 人口をヒートマップで表示する例
layer = pdk.Layer(
    "HeatmapLayer",
    data=df,
    get_position=["経度", "緯度"],
    get_weight="人口",
)
```

**Folium（Pythonからのインタラクティブ地図）**

PythonコードからLeaflet.jsの地図を生成できるライブラリ。Jupyter Notebookとの相性が良く、分析結果をそのままインタラクティブ地図に出力できます。

```python
import folium

m = folium.Map(location=[35.68, 139.69], zoom_start=10)
folium.GeoJson("data/japan.geojson").add_to(m)
m.save("output/map.html")
```

---

## ArcGIS Proを深く学ぶ

大学でArcGIS Proのライセンスが使える場合：

- **ModelBuilder：** GUIで空間解析のワークフローを構築できる
- **ArcPy：** PythonからArcGIS Proの機能を呼び出せるライブラリ
- **ArcGIS Online：** クラウドで地図を共有・公開できるサービス

---

## 参考書・学習リソース

| リソース | 内容 |
|---|---|
| [地理情報科学教育用スライド（GIS-STARS）](https://gis-stars.net/) | 日本語のGIS教育資料 |
| [GeoPandas公式ドキュメント](https://geopandas.org/) | 英語だが例が豊富 |
| [Leaflet.js公式ドキュメント](https://leafletjs.com/reference.html) | APIリファレンス |
| [地理情報システム学会](https://www.gisa.jp/) | 学術情報・学会誌 |
| 浅見泰司ほか編『地理情報科学』（朝倉書店） | 日本語の標準的な教科書 |

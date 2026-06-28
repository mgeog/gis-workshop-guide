# 3-3　GeoPandasでデータを読む

GeoPandasはPandasの拡張ライブラリで、表形式のデータ操作にジオメトリ（地理形状）の扱いを追加したものです。「QGISの属性テーブルをPythonで操作できるようにしたもの」と考えると理解しやすいです。

---

## GeoDataFrameの構造

GeoPandasのデータ構造は **GeoDataFrame** と呼ばれます。Pandasの DataFrame に `geometry` 列が加わった形です。

```
通常のDataFrame（pandas）：
┌────┬──────────┬────────┐
│    │ name     │ pop    │
├────┼──────────┼────────┤
│ 0  │ 千代田区  │ 66680  │
│ 1  │ 中央区    │ 170469 │
└────┴──────────┴────────┘

GeoDataFrame（geopandas）：← geometry列が追加されている
┌────┬──────────┬────────┬──────────────────────────────────┐
│    │ name     │ pop    │ geometry                         │
├────┼──────────┼────────┼──────────────────────────────────┤
│ 0  │ 千代田区  │ 66680  │ POLYGON((139.73 35.70, ...))    │
│ 1  │ 中央区    │ 170469 │ POLYGON((139.77 35.68, ...))    │
└────┴──────────┴────────┴──────────────────────────────────┘
```

---

## シェープファイルの読み込み

```python
import geopandas as gpd

# シェープファイルを読み込む
gdf = gpd.read_file(
    "data/N03-20_GML/N03-20_230101.shp",
    encoding="shift_jis"    # 国土数値情報はShift-JIS
)

# 基本情報を確認する
print(f"レコード数: {len(gdf)}")         # → 1927 など
print(f"列名: {gdf.columns.tolist()}")   # → ['N03_001', 'N03_004', ...]
print(f"CRS: {gdf.crs}")                 # → EPSG:6668
print()
print(gdf.head(3))                        # 最初の3行を表示
```

出力例：

```
レコード数: 1927
列名: ['N03_001', 'N03_002', 'N03_003', 'N03_004', 'N03_007', 'geometry']
CRS: EPSG:6668

  N03_001 N03_002 N03_003  N03_004 N03_007  \
0    北海道    None    None   札幌市北区   01101
1    北海道    None    None   札幌市東区   01103
...
                                            geometry
0  POLYGON ((141.34823 43.13245, ...))
1  POLYGON ((141.37456 43.06234, ...))
```

---

## データの基本確認

```python
# データ型の確認
print(gdf.dtypes)
# → N03_001    object（テキスト型）
#   N03_007    object
#   geometry   geometry

# 全体の地理的な範囲（bounding box）
print(gdf.total_bounds)
# → [最小経度, 最小緯度, 最大経度, 最大緯度]
# → [122.934   20.425  153.987  45.557]

# NULLの件数を列ごとに確認
print(gdf.isnull().sum())
```

---

## データの絞り込み（フィルタリング）

Pandasと同じ記法が使えます。

```python
# 東京都だけ抽出
tokyo = gdf[gdf["N03_001"] == "東京都"]
print(f"東京都の市区町村数: {len(tokyo)}")   # → 62

# 特定の市区町村コードで抽出
chiyoda = gdf[gdf["N03_007"] == "13101"]

# 複数条件：東京都 かつ 区
tokyo_ku = gdf[
    (gdf["N03_001"] == "東京都") &
    (gdf["N03_004"].str.endswith("区"))
]
print(f"東京23区: {len(tokyo_ku)}")          # → 23

# 文字列の部分一致（大阪市を含む自治体）
osaka_city = gdf[gdf["N03_004"].str.contains("大阪市")]
```

!!! tip "フィルタリングは元のgdfを変更しない"
    `tokyo = gdf[...]` は `gdf` のコピーではなく「ビュー」です。`tokyo` を編集すると `gdf` にも影響する場合があります。独立したコピーが必要な場合は `tokyo = gdf[...].copy()` としてください。

---

## CRSの操作

```python
# 現在のCRSを確認
print(gdf.crs)   # → EPSG:6668

# WGS84（EPSG:4326）に変換 ← Leaflet.js用
gdf_wgs = gdf.to_crs(epsg=4326)

# Web Mercator（EPSG:3857）に変換 ← Web地図タイルとの重ね合わせ
gdf_web = gdf.to_crs(epsg=3857)

# 平面直角第9系（EPSG:6677）に変換 ← 東京周辺の精密計算
gdf_proj = gdf.to_crs(epsg=6677)
```

---

## ジオメトリの操作

```python
# 面積を計算（必ずメートル単位の投影座標系で）
gdf_proj = gdf.to_crs(epsg=6677)
gdf["面積_km2"] = gdf_proj.geometry.area / 1_000_000

# 重心を計算
gdf_proj["centroid"] = gdf_proj.geometry.centroid

# 境界線の長さを計算
gdf_proj["周囲長_km"] = gdf_proj.geometry.length / 1_000

# バウンディングボックス（地物の矩形範囲）
bbox = gdf.geometry.bounds   # minx, miny, maxx, maxy の列が返る
```

!!! warning "面積は必ずメートル単位の座標系で計算する"
    ```python
    # ❌ 誤り：緯度経度のまま計算（単位が「平方度」で意味がない）
    gdf.geometry.area

    # ✅ 正しい：平面直角座標系に変換してから計算
    gdf.to_crs(epsg=6677).geometry.area / 1_000_000  # → km²
    ```

---

## ファイルの書き出し

```python
# GeoJSONとして書き出す（Leaflet.js用）
gdf_wgs.to_file("output/japan.geojson", driver="GeoJSON")

# GeoPackageとして書き出す（QGIS用・長期保存）
gdf.to_file("output/japan.gpkg", driver="GPKG")

# CSVとして書き出す（geometry列を除いた属性のみ）
gdf.drop(columns=["geometry"]).to_csv("output/attributes.csv", index=False)
```

---

## GeoDataFrameをシンプルに可視化する

```python
import matplotlib.pyplot as plt

# 1行で地図表示（デバッグ・確認用）
gdf.plot()
plt.show()

# 東京都だけ表示
gdf[gdf["N03_001"] == "東京都"].plot(color="lightblue", edgecolor="gray")
plt.title("東京都 市区町村界")
plt.axis("off")
plt.show()
```

詳しい地図の描き方は次のページで扱います。

---

[:material-arrow-right: 3-4　静的地図を描く](static-map.md)

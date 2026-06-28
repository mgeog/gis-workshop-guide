# 4-3　GeoJSONを地図に表示する

GeoJSONはLeaflet.jsが最もネイティブに扱えるデータ形式です。`L.geoJSON()` を使ってポリゴンを地図上に重ねます。

---

## GeoJSONの構造の復習

![GeoJSONの構造](../images/chapter4/geojson_structure.svg)

---

## PythonでGeoJSONを準備する

シェープファイル（N03）をLeaflet用のGeoJSONに変換します。

```python
import geopandas as gpd
import pandas as pd

# ── 1. シェープファイルを読み込む ────────────────────────
gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")

# ── 2. CSVをジョインする ─────────────────────────────────
pop = pd.read_csv("data/population.csv", dtype={"地域コード": str})
pop["地域コード"] = pop["地域コード"].str.zfill(5)
gdf["N03_007"]   = gdf["N03_007"].str.zfill(5)
gdf = gdf.merge(pop, left_on="N03_007", right_on="地域コード", how="left")

# ── 3. 必要な列だけ残す（ファイルサイズ削減） ─────────────
cols = ["N03_001", "N03_004", "N03_007", "総人口", "geometry"]
gdf = gdf[cols].copy()

# ── 4. 列名を日本語からASCIIに変換（JS側での扱いを簡単に） ─
gdf = gdf.rename(columns={
    "N03_001": "pref",
    "N03_004": "city",
    "N03_007": "code",
    "総人口":  "population"
})

# ── 5. WGS84に変換してGeoJSONとして書き出す ──────────────
gdf_wgs = gdf.to_crs(epsg=4326)
gdf_wgs.to_file("docs/data/japan.geojson", driver="GeoJSON")

print(f"GeoJSON出力完了。サイズ: {gdf_wgs.__sizeof__()}")
```

!!! tip "ファイルサイズが大きい場合は簡略化する"
    全国市区町村のGeoJSONは数十MBになることがあります。Web公開には大きすぎる場合は `simplify()` で形状を簡略化できます。

    ```python
    gdf_wgs = gdf.to_crs(epsg=4326)
    gdf_simple = gdf_wgs.copy()
    gdf_simple.geometry = gdf_wgs.geometry.simplify(
        tolerance=0.001,       # 簡略化の度合い（0.001度 ≈ 100m）
        preserve_topology=True # トポロジーを保持（穴あきポリゴンを維持）
    )
    gdf_simple.to_file("docs/data/japan.geojson", driver="GeoJSON")
    ```

---

## fetchでGeoJSONを読み込む

```html
<script>
const map = L.map("map").setView([36.5, 137.0], 5);

L.tileLayer(
  "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png",
  { attribution: "© 国土地理院", maxZoom: 18 }
).addTo(map);

// GeoJSONを非同期で読み込む
fetch("data/japan.geojson")
  .then(response => response.json())
  .then(data => {
    L.geoJSON(data).addTo(map);
    console.log("GeoJSON読み込み完了");
  })
  .catch(error => {
    console.error("読み込みエラー：", error);
  });
</script>
```

!!! warning "file://プロトコルではfetchが動かない"
    `fetch()` はセキュリティ上、`file://` プロトコルではブロックされます。必ず `python -m http.server` か VS Code Live Server でローカルサーバーを使ってください。

---

## `L.geoJSON()` のオプション

```javascript
fetch("data/japan.geojson")
  .then(r => r.json())
  .then(data => {

    const geojsonLayer = L.geoJSON(data, {

      // ① ポリゴンのスタイルを設定する
      style: function(feature) {
        return {
          color:       "#555",       // 境界線の色
          weight:      0.5,          // 境界線の太さ（px）
          fillColor:   "#88b4d4",    // 塗りつぶしの色
          fillOpacity: 0.7           // 塗りつぶしの透明度（0〜1）
        };
      },

      // ② 各地物に処理を追加する（クリックイベントなど）
      onEachFeature: function(feature, layer) {
        // クリック時にポップアップを表示
        layer.bindPopup(
          "<b>" + feature.properties.pref + " " +
          feature.properties.city + "</b><br>" +
          "人口：" + (feature.properties.population
                      ? feature.properties.population.toLocaleString()
                      : "データなし") + " 人"
        );
      }

    }).addTo(map);

    // レイヤ全体にズームする
    map.fitBounds(geojsonLayer.getBounds());
  });
```

<!-- screenshot: GeoJSONのポリゴンが地図上に表示されている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GeoJSONポリゴンが地図上に表示されている状態（ポリゴンがうっすら青色で全国に広がっている）**

---

## `style` オプションのプロパティ一覧

| プロパティ | 型 | デフォルト | 説明 |
|---|---|---|---|
| `color` | string | `"#3388ff"` | 境界線の色（HEX・色名） |
| `weight` | number | `3` | 境界線の太さ（px） |
| `opacity` | number | `1` | 境界線の透明度（0〜1） |
| `fillColor` | string | `color` と同じ | 塗りつぶしの色 |
| `fillOpacity` | number | `0.2` | 塗りつぶしの透明度 |
| `dashArray` | string | `null` | 破線（例：`"5, 10"`） |
| `lineCap` | string | `"round"` | 線端の形 |

---

## GeoJSONのデータに問題がある場合の確認方法

```javascript
fetch("data/japan.geojson")
  .then(r => r.json())
  .then(data => {
    console.log("features数:", data.features.length);
    console.log("最初のfeature:", data.features[0]);
    console.log("properties:", data.features[0].properties);
    // → ここで列名・値の型を確認する
  });
```

---

[:material-arrow-right: 4-4　ポップアップを追加する](popup.md)

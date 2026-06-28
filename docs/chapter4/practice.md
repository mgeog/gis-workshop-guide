# やってみよう

第4章で学んだHTML・Leaflet.js・GeoJSONを使って、インタラクティブな地図を完成させます。

---

## 完成イメージ

- 市区町村または都道府県の境界ポリゴンが表示される
- ポリゴンが統計データ（人口・高齢化率など）で色分けされている
- ポリゴンをクリックするとポップアップで詳細情報が表示される
- マウスオーバーでポリゴンがハイライトされる
- 右下に凡例が表示されている

---

## 課題A　最小構成の地図を動かす（基礎）

以下のコードを `index.html` として保存し、ローカルサーバーで開いてください。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>はじめてのLeaflet地図</title>
  <link rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style> body{margin:0;} #map{height:100vh;} </style>
</head>
<body>
  <div id="map"></div>
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const map = L.map("map").setView([35.68, 139.69], 10);
    L.tileLayer(
      "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png",
      { attribution: "© 国土地理院", maxZoom: 18 }
    ).addTo(map);
  </script>
</body>
</html>
```

確認事項：

- [ ] `python -m http.server 8000` でサーバーを起動した
- [ ] `http://localhost:8000` でブラウザを開いた
- [ ] 地図（ベースマップ）が表示された
- [ ] ズーム・パンが動作する

---

## 課題B　GeoJSONを表示してポップアップを付ける（標準）

### ステップ1：GeoJSONを準備する

第3章のPythonスクリプトを使って `docs/data/japan.geojson` を作成します（第3章の課題でも使ったもの）。

```python
import geopandas as gpd
import pandas as pd

gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")
pop = pd.read_csv("data/population.csv", dtype={"地域コード": str})
pop["地域コード"] = pop["地域コード"].str.zfill(5)
gdf["N03_007"]   = gdf["N03_007"].str.zfill(5)
gdf = gdf.merge(pop, left_on="N03_007", right_on="地域コード", how="left")

gdf = gdf[["N03_001", "N03_004", "N03_007", "総人口", "geometry"]].copy()
gdf = gdf.rename(columns={
    "N03_001": "pref", "N03_004": "city",
    "N03_007": "code", "総人口":  "population"
})
gdf.to_crs(epsg=4326).to_file("docs/data/japan.geojson", driver="GeoJSON")
print("完了")
```

### ステップ2：GeoJSONを地図に表示する

`index.html` にGeoJSONの読み込みコードを追加します。

```javascript
fetch("data/japan.geojson")
  .then(r => r.json())
  .then(data => {
    L.geoJSON(data, {
      style: { color: "#666", weight: 0.4,
               fillColor: "#88b4d4", fillOpacity: 0.6 },
      onEachFeature: function(feature, layer) {
        const p = feature.properties;
        layer.bindPopup(
          `<b>${p.pref} ${p.city}</b><br>` +
          `人口：${p.population != null
                  ? p.population.toLocaleString() + " 人"
                  : "データなし"}`
        );
      }
    }).addTo(map);
  });
```

確認事項：

- [ ] GeoJSONのポリゴンが表示された
- [ ] ポリゴンをクリックするとポップアップが表示された
- [ ] ポップアップに市区町村名と人口が表示された

---

## 課題C　コロプレス図に仕上げる（標準）

4-5節の完全実装コードを参考に、人口で色分けしたコロプレス図を作ります。

実装すべき機能：

- [ ] `getColor()` 関数で値に応じた色を返す
- [ ] `style()` 関数で `fillColor` を設定する
- [ ] マウスオーバーでハイライト・マウスアウトで元に戻す
- [ ] 右下に凡例（`L.control()`）を追加する

<!-- screenshot: 完成したコロプレス図のスクリーンショット -->
!!! info "📸 スクリーンショット挿入位置"
    **図：課題Cの完成形（コロプレス図＋凡例＋ポップアップ）**

---

## 課題D　発展機能を追加する（発展）

### D-1：カラーパレットを切り替えるボタンを追加する

```html
<div id="controls" style="
  position: fixed; top: 10px; left: 50px;
  z-index: 1000; background: white;
  padding: 10px; border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.25);">
  <b>表示データ：</b>
  <button onclick="updateMap('population')">人口</button>
  <button onclick="updateMap('aging_rate')">高齢化率</button>
</div>
```

```javascript
let currentColumn = "population";

function updateMap(column) {
  currentColumn = column;
  geojsonLayer.setStyle(style);   // style関数を再適用
}

function style(feature) {
  const value = feature.properties[currentColumn];
  return {
    fillColor:   getColor(value, currentColumn),
    fillOpacity: 0.75,
    color:       "#fff",
    weight:      0.4
  };
}
```

### D-2：検索ボックスを追加する

都道府県名を入力すると、その都道府県のポリゴンにズームします。

```javascript
document.getElementById("search").addEventListener("input", function(e) {
  const query = e.target.value.trim();
  if (!query) return;

  geojsonLayer.eachLayer(function(layer) {
    if (layer.feature.properties.pref === query) {
      map.fitBounds(layer.getBounds());
      layer.openPopup();
    }
  });
});
```

### D-3：データをクリックして集計する

複数のポリゴンを選択して合計人口を表示します（[japan-city-population-count](https://mgeog.github.io/japan-city-population-count/) と同様の機能）。

```javascript
let selectedTotal = 0;
const selected = new Set();

layer.on("click", function(e) {
  const code = feature.properties.code;
  const pop  = feature.properties.population ?? 0;

  if (selected.has(code)) {
    selected.delete(code);
    selectedTotal -= pop;
    e.target.setStyle({ fillOpacity: 0.75 });
  } else {
    selected.add(code);
    selectedTotal += pop;
    e.target.setStyle({ fillOpacity: 1.0, color: "#e74c3c", weight: 2 });
  }

  document.getElementById("total").textContent =
    "選択中：" + selectedTotal.toLocaleString() + " 人";
});
```

---

## 提出チェックリスト

完成したら以下を確認してください。

- [ ] `http://localhost:8000` で地図が表示される
- [ ] GeoJSONのポリゴンが色分けされて表示されている
- [ ] ポリゴンをクリックするとポップアップが表示される
- [ ] マウスオーバーでハイライトされる
- [ ] 凡例が表示されている（単位・出典を含む）
- [ ] スマートフォン幅でもレイアウトが崩れない

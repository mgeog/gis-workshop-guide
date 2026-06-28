# 4-5　コロプレス図のスタイル

属性値（人口・高齢化率など）に応じてポリゴンの色を変える「コロプレス図」をLeaflet.jsで実装します。色の決定ロジックをJavaScriptの関数として実装し、`L.geoJSON()` の `style` オプションに渡します。

---

## 色分けの仕組み

```
属性値（population）
    ↓
getColor(value) 関数（閾値と色の対応表）
    ↓
16進カラーコード（"#bd0026" など）
    ↓
style オプション → fillColor に設定
    ↓
地図上のポリゴンが色分けされる
```

---

## コロプレス図の完全実装

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>市区町村別 総人口（2020年）</title>
  <link rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    body { margin: 0; font-family: "Noto Sans JP", sans-serif; }
    #map { height: 100vh; }

    /* 凡例のスタイル */
    .legend {
      background: white;
      padding: 12px 16px;
      border-radius: 6px;
      box-shadow: 0 1px 5px rgba(0,0,0,0.3);
      line-height: 1.8;
      font-size: 12px;
    }
    .legend-title {
      font-weight: bold;
      font-size: 13px;
      margin-bottom: 6px;
      border-bottom: 1px solid #ddd;
      padding-bottom: 4px;
    }
    .legend i {
      display: inline-block;
      width: 18px;
      height: 18px;
      margin-right: 6px;
      vertical-align: middle;
      border: 1px solid #ccc;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
  // ────────────────────────────────────────────
  // 1. 地図の初期化
  // ────────────────────────────────────────────
  const map = L.map("map").setView([36.5, 137.5], 5);

  L.tileLayer(
    "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png",
    { attribution: "© 国土地理院", maxZoom: 18 }
  ).addTo(map);

  // ────────────────────────────────────────────
  // 2. 色の設定
  // ────────────────────────────────────────────
  // 閾値と色の対応（値が大きいほど濃い色）
  const breaks = [500000, 200000, 100000, 50000, 20000];
  const palette = ["#bd0026", "#f03b20", "#fd8d3c", "#fecc5c", "#ffffb2"];

  function getColor(value) {
    if (value == null) return "#cccccc";   // データなし → グレー
    for (let i = 0; i < breaks.length; i++) {
      if (value >= breaks[i]) return palette[i];
    }
    return palette[palette.length - 1];   // 最小クラス
  }

  function style(feature) {
    return {
      fillColor:   getColor(feature.properties.population),
      fillOpacity: 0.75,
      color:       "#fff",
      weight:      0.4
    };
  }

  // ────────────────────────────────────────────
  // 3. インタラクション（ハイライト・ポップアップ）
  // ────────────────────────────────────────────
  let geojsonLayer;

  function onEachFeature(feature, layer) {
    const p = feature.properties;

    layer.bindPopup(`
      <div style="min-width:180px;">
        <div style="font-weight:bold; font-size:15px; margin-bottom:6px;">
          ${p.city ?? "不明"}
        </div>
        <div style="color:#666; font-size:12px; margin-bottom:8px;">${p.pref ?? ""}</div>
        <table style="width:100%; font-size:13px; border-collapse:collapse;">
          <tr>
            <td style="padding:3px 0; color:#555;">総人口</td>
            <td style="padding:3px 0; text-align:right; font-weight:bold;">
              ${p.population != null ? p.population.toLocaleString() + " 人" : "—"}
            </td>
          </tr>
          <tr style="border-top:1px solid #eee;">
            <td style="padding:3px 0; color:#555;">市区町村コード</td>
            <td style="padding:3px 0; text-align:right; color:#888; font-size:11px;">
              ${p.code}
            </td>
          </tr>
        </table>
      </div>
    `, { maxWidth: 260 });

    layer.on({
      mouseover: function(e) {
        e.target.setStyle({ weight: 2, color: "#333", fillOpacity: 0.9 });
        e.target.bringToFront();
      },
      mouseout: function(e) {
        geojsonLayer.resetStyle(e.target);
      }
    });
  }

  // ────────────────────────────────────────────
  // 4. GeoJSONの読み込みと表示
  // ────────────────────────────────────────────
  fetch("data/japan.geojson")
    .then(r => r.json())
    .then(data => {
      geojsonLayer = L.geoJSON(data, {
        style: style,
        onEachFeature: onEachFeature
      }).addTo(map);
    })
    .catch(err => console.error("GeoJSON読み込みエラー:", err));

  // ────────────────────────────────────────────
  // 5. 凡例の追加
  // ────────────────────────────────────────────
  const legend = L.control({ position: "bottomright" });

  legend.onAdd = function() {
    const div = L.DomUtil.create("div", "legend");

    div.innerHTML = `<div class="legend-title">総人口（人）</div>`;

    // 閾値ごとに色見本を生成
    const labels = [
      "500,001 以上",
      "200,001〜500,000",
      "100,001〜200,000",
      " 50,001〜100,000",
      " 20,001〜 50,000",
      " 20,000 以下"
    ];

    palette.forEach((color, i) => {
      div.innerHTML +=
        `<i style="background:${color};"></i> ${labels[i]}<br>`;
    });
    div.innerHTML +=
      `<i style="background:#cccccc;"></i> データなし`;
    div.innerHTML +=
      `<div style="margin-top:8px; font-size:10px; color:#888;">
        出典：国勢調査2020（総務省）<br>
        分類：等比間隔（手動設定）
      </div>`;

    return div;
  };

  legend.addTo(map);

  </script>
</body>
</html>
```

<!-- screenshot: 完成したコロプレス図（凡例・ポップアップ・ハイライト付き） -->
!!! info "📸 スクリーンショット挿入位置"
    **図：完成したコロプレス図（凡例が右下に表示され、ポリゴンが色分けされている状態）**

!!! info "📸 スクリーンショット挿入位置"
    **図：ポリゴンをクリックしてポップアップが表示されている状態（市区町村名・人口が表示）**

---

## 閾値の設定方法

手動で閾値を設定する際は、データの分布をヒストグラムで確認してから決めます。

```python
# Python でデータの分布を確認する
import geopandas as gpd
import matplotlib.pyplot as plt
import japanize_matplotlib

gdf = gpd.read_file("data/japan.geojson")
gdf["population"].dropna().hist(bins=50, figsize=(10, 4))
plt.xlabel("総人口（人）")
plt.ylabel("市区町村数")
plt.title("総人口の分布")
plt.tight_layout()
plt.savefig("output/population_hist.png", dpi=150)
plt.show()
```

---

## カラーパレットの選び方

Leaflet.jsで使う色コードは [ColorBrewer](https://colorbrewer2.org/) から選ぶのが確実です。

```javascript
// 逐次型（Sequential）：値の大小
const yl_or_rd = ["#ffffb2", "#fecc5c", "#fd8d3c", "#f03b20", "#bd0026"];
const blues    = ["#eff3ff", "#bdd7e7", "#6baed6", "#3182bd", "#08519c"];

// 発散型（Diverging）：正負・増減
const rd_bu    = ["#d7191c", "#fdae61", "#ffffbf", "#abd9e9", "#2c7bb6"];

// 色覚多様性対応：viridis系
const viridis  = ["#440154", "#3b528b", "#21918c", "#5ec962", "#fde725"];
```

---

## `L.control()` で地図コントロールを追加する

凡例以外にも同じ仕組みで様々なコントロールを追加できます。

```javascript
// タイトルコントロール
const title = L.control({ position: "topleft" });
title.onAdd = function() {
  const div = L.DomUtil.create("div", "map-title");
  div.innerHTML = "<h3 style='margin:0;'>市区町村別 総人口（2020年）</h3>";
  div.style.cssText = "background:white;padding:10px;border-radius:4px;";
  return div;
};
title.addTo(map);
```

---

[:material-arrow-right: やってみよう](practice.md)

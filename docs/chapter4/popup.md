# 4-4　ポップアップを追加する

地図上のポリゴンをクリックしたときに情報ウィンドウ（ポップアップ）を表示します。これがあることで地図がインタラクティブになり、属性データを読み取れるようになります。

---

## 基本のポップアップ

`bindPopup()` で地物にポップアップを紐付けます。

```javascript
fetch("data/japan.geojson")
  .then(r => r.json())
  .then(data => {

    L.geoJSON(data, {
      onEachFeature: function(feature, layer) {

        // ポップアップの内容をHTML文字列で指定する
        const p = feature.properties;
        const popupContent =
          "<b>" + p.pref + " " + p.city + "</b><br>" +
          "人口：" + p.population.toLocaleString() + " 人";

        layer.bindPopup(popupContent);
      }
    }).addTo(map);
  });
```

`.toLocaleString()` は数値に3桁区切りカンマを付けます（例：`66680` → `66,680`）。

<!-- screenshot: ポリゴンをクリックしてポップアップが表示されている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：市区町村ポリゴンをクリックしてポップアップが表示されている状態（市区町村名と人口が表示）**

---

## テンプレートリテラル（推奨）

文字列の連結が多くなったら、テンプレートリテラル（バッククォート `\`` ）を使うと読みやすくなります。

```javascript
onEachFeature: function(feature, layer) {
  const p = feature.properties;

  // テンプレートリテラル：${変数} で埋め込む
  const content = `
    <div style="min-width: 160px;">
      <h4 style="margin: 0 0 8px; border-bottom: 2px solid #e74c3c; padding-bottom: 4px;">
        ${p.pref}
      </h4>
      <b>${p.city}</b><br>
      <table style="width: 100%; margin-top: 6px; font-size: 13px;">
        <tr>
          <td>総人口</td>
          <td style="text-align: right;"><b>${(p.population ?? "—").toLocaleString()}</b> 人</td>
        </tr>
        <tr>
          <td>高齢化率</td>
          <td style="text-align: right;"><b>${p.aging_rate ? p.aging_rate.toFixed(1) : "—"}</b> %</td>
        </tr>
        <tr>
          <td>市区町村コード</td>
          <td style="text-align: right; color: #666;">${p.code}</td>
        </tr>
      </table>
    </div>
  `;

  layer.bindPopup(content, {
    maxWidth: 240,     // ポップアップの最大幅（px）
    className: "custom-popup"
  });
}
```

---

## マウスオーバーでハイライト

クリックだけでなく、マウスが乗ったときに境界線を強調することで地物がクリックできると伝えられます。

```javascript
onEachFeature: function(feature, layer) {

  // ポップアップを設定
  layer.bindPopup(feature.properties.city);

  // マウスオーバー：ハイライト
  layer.on("mouseover", function(e) {
    e.target.setStyle({
      weight: 2.5,
      color: "#e74c3c",
      fillOpacity: 0.85
    });
    // スタックの最前面に移動（隣のポリゴンの境界線より前に出す）
    e.target.bringToFront();
  });

  // マウスアウト：元に戻す
  layer.on("mouseout", function(e) {
    geojsonLayer.resetStyle(e.target);
    // geojsonLayer は let で宣言した参照（後述）
  });

  // クリック：地図をズーム
  layer.on("click", function(e) {
    map.fitBounds(e.target.getBounds(), { padding: [40, 40] });
  });
}
```

!!! warning "geojsonLayer は let で宣言する"
    `resetStyle()` を呼ぶには `geojsonLayer` への参照が必要です。`const` で宣言しても動きますが、`onEachFeature` の定義より前に宣言してください。

    ```javascript
    let geojsonLayer;  // ← fetchの外で宣言

    fetch("data/japan.geojson")
      .then(r => r.json())
      .then(data => {
        geojsonLayer = L.geoJSON(data, {
          onEachFeature: function(feature, layer) {
            layer.on("mouseout", e => geojsonLayer.resetStyle(e.target));
          }
        }).addTo(map);
      });
    ```

---

## 情報パネル（サイドバー）

ポップアップの代わりに、画面隅に固定の情報パネルを表示する方法です。クリックするたびに内容が更新されます。

```html
<!-- HTMLにパネルを追加 -->
<div id="info" class="info-panel">
  <h4>市区町村を選択してください</h4>
</div>

<style>
  .info-panel {
    position: fixed;
    top: 10px;
    right: 10px;
    z-index: 1000;          /* 地図の上に重ねる */
    background: white;
    padding: 14px 18px;
    border-radius: 6px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.25);
    min-width: 200px;
    font-family: sans-serif;
  }
  .info-panel h4 { margin: 0 0 8px; color: #333; }
</style>
```

```javascript
// クリック時にパネルを更新する
layer.on("click", function(e) {
  const p = e.target.feature.properties;
  document.getElementById("info").innerHTML = `
    <h4>${p.pref}</h4>
    <b>${p.city}</b><br>
    人口：${p.population ? p.population.toLocaleString() : "—"} 人
  `;
});
```

<!-- screenshot: 右上に情報パネルが表示されている地図 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：画面右上に情報パネルが表示されている状態（市区町村をクリックして情報が更新されている）**

---

## NULLデータの処理

e-StatのデータがないポリゴンはCSVとジョインできずに `null` になります。ポップアップで `null` がそのまま表示されないように処理します。

```javascript
// ?? は「nullまたはundefinedの場合に右辺を使う」（Nullish Coalescing演算子）
const pop = p.population ?? "データなし";

// 三項演算子でも書ける
const pop = p.population !== null ? p.population.toLocaleString() + " 人" : "データなし";

// 数値型かどうかを確認してから演算する
const rate = typeof p.aging_rate === "number"
  ? p.aging_rate.toFixed(1) + " %"
  : "—";
```

---

[:material-arrow-right: 4-5　コロプレス図のスタイル](style.md)

# 4-2　Leaflet.jsとは

**Leaflet.js** はブラウザで動くインタラクティブ地図を作るためのJavaScriptライブラリです。オープンソース・無料・軽量で、世界中の地図アプリケーションで使われています。この指南書の既存作品（[japan-city-population-count](https://mgeog.github.io/japan-city-population-count/)）もLeaflet.jsで作られています。

---

## Leaflet.jsの特徴

| 特徴 | 内容 |
|---|---|
| 無料・オープンソース | MITライセンス。商用・非商用問わず利用可 |
| 軽量（約42KB） | gzip圧縮で約42KB。読み込みが速い |
| モバイル対応 | タッチ・ピンチズーム・スワイプに対応 |
| GeoJSONを直接読める | `L.geoJSON()` でGeoJSONをそのまま地図に表示 |
| プラグインが豊富 | クラスタリング・ヒートマップ・フルスクリーンなど |
| 学習コストが低い | 最小構成は10行程度で地図が表示できる |

---

## HTMLファイルの構造

![Leaflet.jsのHTMLファイル構造](../images/chapter4/leaflet_structure.svg)

---

## 最小構成のLeaflet地図

以下のコードを `index.html` として保存してブラウザで開きます。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>はじめてのLeaflet地図</title>

  <!-- ① LeafletのCSSをCDNから読み込む -->
  <link rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />

  <style>
    body { margin: 0; padding: 0; }
    #map { height: 100vh; width: 100%; }
    /* ↑ height が設定されていないと地図が表示されない！ */
  </style>
</head>
<body>

  <!-- ② 地図を表示するコンテナ -->
  <div id="map"></div>

  <!-- ③ LeafletのJSをCDNから読み込む（必ず</body>の直前に） -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
    // ④ 地図を初期化する
    const map = L.map("map").setView([35.68, 139.69], 10);
    //                                ↑緯度    ↑経度    ↑ズームレベル

    // ⑤ 背景地図（タイルレイヤ）を追加する
    L.tileLayer(
      "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png",
      {
        attribution: '© <a href="https://maps.gsi.go.jp/development/ichiran.html">国土地理院</a>',
        maxZoom: 18
      }
    ).addTo(map);
  </script>

</body>
</html>
```

---

## コードの読み方

### `L.map("map")`

`L` はLeafletのグローバルオブジェクトです（Leaflet全機能への入口）。`"map"` は `<div id="map">` を指定しています。

### `.setView([緯度, 経度], ズームレベル)`

地図の初期表示位置を設定します。

!!! warning "Leafletの座標は [緯度, 経度] の順"
    GeoJSONは `[経度, 緯度]` の順ですが、Leafletは `[緯度, 経度]` の順です。混同するとポリゴンが表示されないバグの原因になります。

```javascript
// Leaflet（緯度, 経度 の順）
map.setView([35.68, 139.69], 10);
L.marker([35.68, 139.69]).addTo(map);

// GeoJSON（経度, 緯度 の順）
"coordinates": [139.69, 35.68]
```

### ズームレベルの目安

| ズームレベル | 表示範囲 |
|---|---|
| 4〜5 | 日本全体が見える |
| 7〜8 | 関東地方〜中部地方程度 |
| 10〜11 | 都市圏（市区町村が識別できる） |
| 14〜15 | 街区レベル（建物の輪郭が見える） |
| 17〜18 | 建物の詳細・歩道が見える |

---

## 使えるベースマップ一覧

ベースマップはLeafletの `tileLayer` で差し替えられます。

```javascript
// 国土地理院 標準地図
L.tileLayer(
  "https://cyberjapandata.gsi.go.jp/xyz/std/{z}/{x}/{y}.png",
  { attribution: "© 国土地理院", maxZoom: 18 }
).addTo(map);

// 国土地理院 淡色地図（データの色分けと干渉しにくい ← 推奨）
L.tileLayer(
  "https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png",
  { attribution: "© 国土地理院", maxZoom: 18 }
).addTo(map);

// 国土地理院 航空写真
L.tileLayer(
  "https://cyberjapandata.gsi.go.jp/xyz/seamlessphoto/{z}/{x}/{y}.jpg",
  { attribution: "© 国土地理院", maxZoom: 18 }
).addTo(map);

// OpenStreetMap
L.tileLayer(
  "https://tile.openstreetmap.org/{z}/{x}/{y}.png",
  {
    attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>',
    maxZoom: 19
  }
).addTo(map);
```

!!! tip "コロプレス図のベースマップには淡色地図を推奨"
    `pale`（淡色地図）は色が薄く、データの色分けと干渉しにくいため、統計地図のベースマップとして最適です。標準地図（`std`）は緑・青が強く、色分けデータが見づらくなることがあります。

---

## 開発者ツールの使い方

Leaflet.jsのデバッグにはブラウザの開発者ツールが必須です。

=== "Windows / Linux"
    `F12` キー

=== "macOS"
    `Cmd + Option + I`

「Console」タブを開いてエラーメッセージを確認します。地図が表示されないときは必ずここを確認してください。

<!-- screenshot: ブラウザの開発者ツール（Consoleタブ）でエラーが表示されている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：ブラウザ開発者ツールのConsoleタブ（Leaflet地図が正常に表示されている状態）**

---

[:material-arrow-right: 4-3　GeoJSONを地図に表示する](geojson.md)

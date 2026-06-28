# 4-1　HTML・CSS・JavaScriptの基礎

Leaflet.jsを使うにはHTMLファイルを書く必要があります。プログラミング未経験でも、3つの言語の役割分担と最低限の文法を理解すれば地図が作れます。

---

## Webページの3層構造

Webページは3つの言語が役割分担して成立しています。

| 言語 | 役割 | 地図での例 |
|---|---|---|
| **HTML** | ページの骨格・要素の配置 | 「ここに地図を置く」`<div id="map">` |
| **CSS** | 見た目・スタイル | 「地図の高さを画面いっぱいにする」 |
| **JavaScript** | 動作・ロジック | 「クリックしたらポップアップを表示する」 |

この3つはすべて1つの `.html` ファイルに書けます。

---

## HTMLの基本構造

```html
<!DOCTYPE html>                         ← HTMLファイルであることを宣言
<html lang="ja">
<head>
  <!-- ↓ ページの設定（画面には表示されない） -->
  <meta charset="UTF-8">               ← 文字コードをUTF-8に指定
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">
  <title>市区町村別人口地図</title>       ← タブに表示されるタイトル

  <!-- CSS（スタイル）はここに書く -->
  <link rel="stylesheet" href="leaflet.css" />
  <style>
    #map { height: 100vh; }            ← 地図の高さを設定
  </style>
</head>
<body>
  <!-- ↓ 画面に表示される内容 -->
  <div id="map"></div>                 ← 地図を表示するコンテナ

  <!-- JavaScript はここに書く（bodyの末尾が標準） -->
  <script src="leaflet.js"></script>
  <script>
    const map = L.map("map");         ← 地図を初期化
    // ...
  </script>
</body>
</html>
```

### 覚えておくべきルール

- タグは `<開く>` と `</閉じる>` がセット。`<div>...</div>` のように囲む
- `<head>` の中は設定（画面に出ない）。`<body>` の中が画面に表示される
- `<!--` と `-->` の間はコメント（実行されない。メモ書きに使う）
- インデント（字下げ）は必須ではないが、読みやすさのために入れる

---

## CSS（スタイル）の文法

```css
セレクタ {
  プロパティ: 値;
  プロパティ: 値;
}
```

**よく使うセレクタ：**

```css
/* body（ページ全体）→ タグ名で選ぶ */
body {
  margin: 0;
  padding: 0;
  font-family: "Noto Sans JP", sans-serif;
}

/* id="map" の要素 → # を付けて選ぶ */
#map {
  height: 100vh;   /* vh = viewport height（画面の高さの100%） */
  width: 100%;
}

/* class="info" の要素 → . を付けて選ぶ */
.info {
  background: white;
  padding: 10px;
  border-radius: 4px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.3);
}
```

!!! danger "height: 100vh の省略は最も多いミス"
    `#map { height: 100vh; }` を書き忘れると、地図エリアの高さが0になって真っ白になります。Leaflet地図が表示されない場合は、まずここを確認してください。

**よく使うCSSプロパティ：**

| プロパティ | 役割 | 例 |
|---|---|---|
| `height` | 高さ | `100vh` `400px` |
| `width` | 幅 | `100%` `600px` |
| `margin` | 外側の余白 | `0` `10px auto` |
| `padding` | 内側の余白 | `10px 15px` |
| `background` | 背景色 | `white` `#f0f0f0` |
| `color` | 文字色 | `#333` `black` |
| `font-size` | 文字サイズ | `14px` `1rem` |
| `border-radius` | 角の丸み | `4px` |
| `position` | 配置方法 | `fixed` `absolute` |

---

## JavaScript（JS）の文法

### 変数の宣言

```javascript
// const：変更しない定数（Leafletオブジェクト・設定値）
const map = L.map("map");
const colors = ["#ffffb2", "#fecc5c", "#fd8d3c", "#f03b20", "#bd0026"];

// let：変更する変数（カウンタ・状態管理）
let selectedCount = 0;
```

`var` は古い書き方です。`const` / `let` を使ってください。

### オブジェクト（辞書型）

```javascript
// { キー: 値 } の形。Leafletのオプション設定でよく使う
const options = {
  attribution: "© 国土地理院",
  maxZoom: 18,
  opacity: 0.8
};

// アクセス方法
console.log(options.maxZoom);          // → 18
console.log(options["attribution"]);   // → "© 国土地理院"
```

### 配列

```javascript
const colors = ["#ffffb2", "#fecc5c", "#fd8d3c"];

// アクセス（0始まり）
console.log(colors[0]);   // → "#ffffb2"
console.log(colors.length);  // → 3

// 繰り返し
colors.forEach(function(color) {
  console.log(color);
});
```

### 関数

```javascript
// 関数定義
function getColor(value) {
  if (value > 500000) return "#bd0026";
  if (value > 200000) return "#f03b20";
  if (value > 100000) return "#fd8d3c";
  if (value > 50000)  return "#fecc5c";
  return "#ffffb2";
}

// 呼び出し
const color = getColor(66680);   // → "#ffffb2"
```

### if文（条件分岐）

```javascript
if (feature.properties.総人口 > 100000) {
  // 10万人以上の場合の処理
  layer.setStyle({ fillColor: "#bd0026" });
} else {
  // それ以外の場合
  layer.setStyle({ fillColor: "#ffffb2" });
}
```

### イベント（クリック処理など）

```javascript
// layer がクリックされたときの処理
layer.on("click", function(e) {
  const name = e.target.feature.properties.N03_004;
  alert("クリック：" + name);
});

// layer にマウスが乗ったとき
layer.on("mouseover", function(e) {
  e.target.setStyle({ weight: 3 });
});
```

### console.log（デバッグの基本）

```javascript
// 値をブラウザのConsoleに出力する
console.log("ここまで実行された");
console.log(feature.properties);   // オブジェクトの中身を確認
console.log(typeof value);         // → "number" / "string" など型を確認
```

---

## ファイルの作成とローカルテスト

### ファイルを作る

テキストエディタ（VS Code推奨）で `index.html` を新規作成し、上の基本構造を貼り付けて保存します。

### ローカルサーバーで確認する

`index.html` をダブルクリックして開くと `file://` プロトコルになり、GeoJSONの読み込みが**セキュリティ制限でブロック**されます。必ずローカルサーバーを使って確認してください。

```bash
# Python（最も手軽）
python -m http.server 8000
# → ブラウザで http://localhost:8000 を開く

# VS Code拡張「Live Server」を使う場合
# → index.htmlを右クリック →「Open with Live Server」
```

<!-- screenshot: VS CodeのLive Serverでindex.htmlを開いている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：VS CodeでLive Serverを使ってLeaflet地図を確認している状態（ブラウザが開いている）**

---

[:material-arrow-right: 4-2　Leaflet.jsとは](leaflet.md)

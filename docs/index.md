# GISで地図を作ろう

**地理学研究会ワークショップ指南書**

---

GISツールを使えば、自分のデータを地図として表現できます。この指南書では、QGIS・Python・Leaflet.jsを使った地図作成を、プログラミング未経験の方でも順を追って学べるよう構成しています。

## この指南書で作れるようになるもの

<div class="grid cards" markdown>

-   :world_map: **コロプレス図**

    ---

    都道府県・市区町村単位のデータを色分けして表現する地図。人口・面積・人口密度など、統計データの可視化に使います。

-   :computer: **インタラクティブ地図**

    ---

    クリックで情報が表示されるウェブ地図。Leaflet.jsを使い、ブラウザで動く地図を作ります。

-   :globe_with_meridians: **GitHub Pagesで公開する地図**

    ---

    作った地図をウェブ上に公開します。URLを共有するだけで誰でも見られる地図になります。

</div>

## 各章の概要

| 章 | 内容 | ツール | 難易度 |
|---|---|---|---|
| [第1章](chapter1/index.md) | 最初の地図を作る | QGIS | ⭐ |
| [第2章](chapter2/index.md) | データを理解する | QGIS | ⭐⭐ |
| [第3章](chapter3/index.md) | Pythonで地図を作る | Python / GeoPandas | ⭐⭐⭐ |
| [第4章](chapter4/index.md) | インタラクティブ地図を作る | Leaflet.js | ⭐⭐⭐ |
| [第5章](chapter5/index.md) | GitHub Pagesで公開する | Git / GitHub | ⭐⭐ |

## はじめる前に

環境の準備が必要です。[第0章 はじめに](chapter0/index.md)から始めてください。

!!! tip "ワークショップで使う場合"
    各章末の「**やってみよう**」セクションが実習課題です。90分のワークショップ1回で1章を目安にしてください。

---

!!! note "データについて"
    この指南書では以下のオープンデータを使用します。

    - [国土数値情報](https://nlftp.mlit.go.jp/ksj/)（国土交通省）
    - [e-Stat 国勢調査](https://www.e-stat.go.jp/)（総務省統計局）
    - [Natural Earth](https://www.naturalearthdata.com/)

    いずれも無料で利用できます。

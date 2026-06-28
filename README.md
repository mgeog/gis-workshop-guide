# GISで地図を作ろう — ワークショップ指南書

地理学研究会向けGIS入門ワークショップの指南書です。QGIS・Python・Leaflet.jsを使った地図作成を、プログラミング未経験者でも学べるよう構成しています。

**公開サイト：** https://mgeog.github.io/gis-workshop-guide/

---

## 各章の内容

| 章 | 内容 | ツール |
|---|---|---|
| 第0章 | はじめに・環境準備 | — |
| 第1章 | QGISで最初の地図を作る | QGIS |
| 第2章 | データを理解する（CRS・ジョイン） | QGIS |
| 第3章 | Pythonで地図を作る | Python / GeoPandas |
| 第4章 | インタラクティブ地図を作る | Leaflet.js |
| 第5章 | GitHub Pagesで公開する | Git / GitHub |

## ローカルでの確認方法

```bash
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000 で確認
```

## デプロイ

`main` ブランチへのpushで GitHub Actions が自動的に GitHub Pages へデプロイします。

## データ出典

- [国土数値情報](https://nlftp.mlit.go.jp/ksj/)（国土交通省）
- [e-Stat 国勢調査](https://www.e-stat.go.jp/)（総務省統計局）
- [Natural Earth](https://www.naturalearthdata.com/)

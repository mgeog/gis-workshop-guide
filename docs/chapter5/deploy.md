# 5-3　GitHub Pagesで公開する

GitHubのリポジトリをそのままウェブサイトとして公開する機能が **GitHub Pages** です。設定は数ステップで完了し、無料でURLが取得できます。

---

## GitHub Pagesの仕組み

```
あなたのリポジトリ（github.com/ユーザー名/リポジトリ名）
  ↓
Settings → Pages で公開設定
  ↓
GitHub がビルド・デプロイ（数分）
  ↓
https://ユーザー名.github.io/リポジトリ名/
  → index.html が表示される
```

GeoJSON・CSS・JSなどの静的ファイルはすべてそのまま公開されます。第4章で作ったLeaflet.jsの地図は完全に静的なので、サーバーサイドの設定なしに公開できます。

---

## 公開手順

### ① リポジトリのSettingsを開く

GitHubのリポジトリページ上部の「Settings」タブをクリックします。

<!-- screenshot: GitHubリポジトリのSettingsタブ -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHubリポジトリのSettingsタブ（ページ上部のナビゲーションバー）**

### ② Pages の設定をする

左メニューの「Pages」をクリック。「Build and deployment」セクションで以下を設定します。

<!-- screenshot: GitHub PagesのSettings画面。Source設定箇所を赤枠で示す -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHub Pagesの設定画面（BranchとFolderの設定箇所を赤枠で示す）**

| 項目 | 設定値 |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` または `/docs` |

- `index.html` がリポジトリのルートにある場合 → `/ (root)`
- `docs/index.html` という構成の場合 → `/docs`

「Save」をクリックします。

### ③ デプロイの完了を待つ

「Pagesの設定が保存されました」というメッセージとともに、数分後に以下のようなURLが表示されます。

```
Your site is live at https://ユーザー名.github.io/リポジトリ名/
```

<!-- screenshot: GitHub PagesのURLが表示されている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：「Your site is live at...」のURLが表示されているGitHub Pagesの設定画面**

### ④ ブラウザで確認する

表示されたURLにアクセスして地図が正常に表示されることを確認します。

---

## ファイルを更新する

地図を修正したい場合は、ローカルで編集してcommit・pushするだけです。数分後に自動で反映されます。

```bash
# index.html を編集した後
git add index.html
git commit -m "ポップアップのデザインを修正（テーブル形式に変更）"
git push origin main
# → 数分後に https://ユーザー名.github.io/... に反映される
```

GitHubのリポジトリページ「Actions」タブでデプロイの進行状況を確認できます。

<!-- screenshot: GitHub ActionsタブでPagesのデプロイが進行中の状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHub ActionsタブでGitHub Pagesのデプロイが完了したログ（緑のチェックマーク）**

---

## よくある問題と対処

**404 エラーが出る**

- Settingsの設定を再確認（Branch・Folderが正しいか）
- リポジトリが Public になっているか確認（PrivateではGitHub Pagesは有料プランのみ）
- `index.html` が設定したフォルダの直下にあるか確認
- 設定後5分ほど待ってからもう一度アクセスする

**地図は表示されるがGeoJSONが読まれない**

ローカルとGitHub Pagesではパスの基準が異なる場合があります。

```javascript
// ローカル（ルートから実行）
fetch("data/japan.geojson")   // ← docs/index.html から見た相対パス

// GitHub Pages（/docs を公開フォルダにした場合）
// docs/ がルートになるため、docs/data/japan.geojson は
fetch("data/japan.geojson")   // ← 同じ記述でOK（docs/が公開ルートになる）
```

!!! tip "ブラウザのキャッシュを確認する"
    更新が反映されているのにブラウザに古い版が残っている場合は `Ctrl + Shift + R`（強制リロード）を試してください。

**GeoJSONのファイルサイズが大きすぎてpushできない**

GitHubの上限は1ファイル100MBです。GeoJSONが大きい場合はPythonで簡略化します。

```python
gdf.geometry = gdf.geometry.simplify(tolerance=0.001, preserve_topology=True)
gdf.to_file("docs/data/japan.geojson", driver="GeoJSON")
```

---

## 独自ドメインの設定（発展）

`mgeog.github.io/japan-population-map` の代わりに `map.yourdomain.com` のような独自ドメインを使いたい場合は、DNS設定とリポジトリのSettings → PagesのCustom domainに記入します（ドメインの取得が別途必要）。

---

[:material-arrow-right: 5-4　READMEの書き方](readme.md)

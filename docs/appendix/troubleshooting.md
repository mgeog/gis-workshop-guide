# よくあるエラーと対処法

---

## QGIS

**シェープファイルを読み込んだら文字化けする**

属性テーブルの文字が「???」や文字化けになっています。

→ レイヤを右クリック →「プロパティ」→「ソース」タブ →「データソースエンコーディング」を `Shift-JIS` または `UTF-8` に変更。国土数値情報は `Shift-JIS` が多い。

---

**CSVとのジョイン後、すべてNULLになる**

→ 結合フィールドのデータ型が一致していない（数値型 vs テキスト型）か、コードの桁数が違う（ゼロ埋めの有無）。QGISの「フィールド計算機」でコードをテキスト型・5桁に統一する。

---

**地図の一部だけしか表示されない（全国データなのに1都道府県しか見えない）**

→ フィルタがかかっている可能性。レイヤを右クリック →「フィルタ」→ フィルタ式を確認し、不要なら「クリア」。

---

## Python / GeoPandas

**`ModuleNotFoundError: No module named 'geopandas'`**

→ 仮想環境が有効化されていない。`conda activate gis` を実行してから再試行。

---

**`UnicodeDecodeError` でシェープファイルが読めない**

```python
# encoding を明示する
gdf = gpd.read_file("N03.shp", encoding="shift_jis")
```

---

**面積を計算したら異常に大きい（または小さい）値になる**

→ 緯度経度のCRS（EPSG:4326 / 6668）のまま `.area` を計算している。平面直角座標系（メートル単位）に変換してから計算する。

```python
gdf_proj = gdf.to_crs(epsg=6677)
gdf_proj["area_km2"] = gdf_proj.geometry.area / 1_000_000
```

---

**`merge()` 後にほとんどのレコードがNaNになる**

→ 結合キーの型またはゼロ埋めが一致していない。

```python
# 両方をテキスト型・5桁ゼロ埋めに統一
gdf["N03_007"] = gdf["N03_007"].astype(str).str.zfill(5)
pop["コード"]  = pop["コード"].astype(str).str.zfill(5)
```

---

**`to_crs()` でエラーが出る**

→ 元のCRSが設定されていない（Noneになっている）。

```python
print(gdf.crs)   # None の場合は手動で設定

gdf = gdf.set_crs(epsg=6668)   # データに合ったEPSGコードを指定
```

---

## Leaflet.js

**地図が真っ白で何も表示されない**

1. ブラウザの開発者ツール（F12）のConsoleタブでエラーを確認する
2. `leaflet.css` の読み込みがあるか確認する（CSSがないと地図の高さが0pxになる）
3. `#map` の CSS に `height` が設定されているか確認する

```css
#map { height: 100vh; }   /* ← これがないと地図が表示されない */
```

---

**GeoJSONが読み込まれない（`Failed to fetch`）**

→ `file://` プロトコルでは `fetch` が動作しない。ローカルサーバーを起動する。

```bash
python -m http.server 8000
```

→ ブラウザで `http://localhost:8000` を開く。

---

**GeoJSONは読めるがポリゴンが表示されない位置がずれている**

→ GeoJSONのCRSがWGS84（EPSG:4326）になっていない。Pythonで変換してから書き出す。

```python
gdf = gdf.to_crs(epsg=4326)
gdf.to_file("data/japan.geojson", driver="GeoJSON")
```

---

## Git / GitHub

**`git push` でエラー：`remote: Support for password authentication was removed`**

→ パスワードの代わりにPersonal Access Token（PAT）が必要。[5-2　リポジトリを作る](../chapter5/repository.md) の「Personal Access Tokenの設定」を参照。

---

**GitHub Pagesにアクセスできない（404エラー）**

→ 設定直後は数分かかる場合がある。それでも404の場合：

1. Settingsの「Pages」でSourceが正しく設定されているか確認（`main` ブランチの `root` または `/docs`）
2. リポジトリがPrivateになっていないか確認（無料プランのGitHub PagesはPublicのみ）
3. `index.html` がSourceに設定したフォルダの直下にあるか確認

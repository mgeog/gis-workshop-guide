# 3-5　CSVとジョインする

第2章でQGISを使ってテーブルジョインを行いました。この節ではPandasの `merge()` を使って同じことをPythonで実現します。コードによるジョインは「どのキーで結合したか」「ゼロ埋めをしたか」が明示的に記録されるため、再現性の観点で重要です。

---

## Pandasの `merge()` によるジョイン

```python
import geopandas as gpd
import pandas as pd

# ── 1. 地図データ（ポリゴン）を読み込む ─────────────────────
gdf = gpd.read_file(
    "data/N03-20_GML/N03-20_230101.shp",
    encoding="shift_jis"
)
print("ポリゴン件数:", len(gdf))   # → 1927

# ── 2. 統計CSV を読み込む ────────────────────────────────────
# dtype=str で読み込むとゼロ埋めが保持される
pop = pd.read_csv("data/population.csv", dtype=str)

# データの最初の数行を確認
print(pop.head(3))
print("CSV件数:", len(pop))
```

---

## コードのゼロ埋め統一（最重要）

ジョイン失敗の最大原因です。必ず最初に確認・修正してください。

```python
# ポリゴン側のコードを確認
print("ポリゴン側:", gdf["N03_007"].head().tolist())
# → ['01101', '01102', '01103', ...]（5桁・ゼロあり）

# CSV側のコードを確認
print("CSV側:    ", pop["地域コード"].head().tolist())
# → ['1101', '1102', '1103', ...]（4桁・ゼロなし）← 不一致！

# ゼロ埋めして5桁に統一する
pop["地域コード"] = pop["地域コード"].str.zfill(5)
gdf["N03_007"]   = gdf["N03_007"].str.zfill(5)

# 統一後に確認
print("統一後:", pop["地域コード"].head().tolist())
# → ['01101', '01102', '01103', ...]（OK）
```

---

## `merge()` の実行

```python
# 数値列を変換しておく（str で読んだため）
pop["総人口"]        = pd.to_numeric(pop["総人口"],        errors="coerce")
pop["65歳以上人口"] = pd.to_numeric(pop["65歳以上人口"], errors="coerce")

# LEFT JOIN でジョイン（ポリゴンが全件残る）
gdf = gdf.merge(
    pop,
    left_on="N03_007",      # ポリゴン側のキー
    right_on="地域コード",   # CSV側のキー
    how="left"               # LEFT JOIN
)

print(f"ジョイン後件数: {len(gdf)}")    # ポリゴン件数と同じなら成功
print(f"NULL件数: {gdf['総人口'].isna().sum()}")  # 0に近いほど良い
```

### ジョインの種類

```python
# how="left"  ← 通常はこれ。ポリゴン全件を保持
# how="inner" ← 両方に存在する行のみ（ポリゴンが消える可能性）
# how="outer" ← 両方の全件（行数が増える可能性）
```

---

## 派生変数の計算

ジョイン後に新しい列を計算で追加します。

```python
# 高齢化率 = 65歳以上人口 ÷ 総人口 × 100
gdf["高齢化率"] = gdf["65歳以上人口"] / gdf["総人口"] * 100

# 人口密度 = 人口 ÷ 面積（km²）
gdf_proj = gdf.to_crs(epsg=6677)                    # 平面直角座標系に変換
gdf["面積_km2"]   = gdf_proj.geometry.area / 1e6    # 面積を計算（m² → km²）
gdf["人口密度"]   = gdf["総人口"] / gdf["面積_km2"]

# 結果の確認
print(gdf[["N03_004", "総人口", "高齢化率", "人口密度"]].head(10).to_string())
```

---

## 集計（dissolve）

市区町村単位のデータを都道府県単位に集計したい場合は `dissolve()` を使います。

```python
# 都道府県単位に集計（人口の合計・ポリゴンを合体）
pref = gdf.dissolve(
    by="N03_001",             # 集計キー（都道府県名）
    aggfunc={
        "総人口":        "sum",    # 合計
        "65歳以上人口": "sum",
        "面積_km2":      "sum"
    }
).reset_index()

# 都道府県単位の高齢化率と人口密度を再計算
pref["高齢化率"] = pref["65歳以上人口"] / pref["総人口"] * 100
pref["人口密度"] = pref["総人口"] / pref["面積_km2"]

print(pref[["N03_001", "総人口", "高齢化率"]].sort_values("高齢化率", ascending=False).head(10))
```

---

## ジョイン結果の確認と診断

```python
# ジョインの品質を確認する関数
def check_join(gdf_merged, value_col, key_col="N03_007"):
    total = len(gdf_merged)
    nulls = gdf_merged[value_col].isna().sum()
    print(f"── ジョイン診断：{value_col} ──")
    print(f"  総件数：{total:,}")
    print(f"  NULL件数：{nulls:,}（{nulls/total*100:.1f}%）")
    print(f"  有効件数：{total - nulls:,}")
    if nulls > 0:
        # NULLになったコードを表示
        null_codes = gdf_merged[gdf_merged[value_col].isna()][key_col].head(5).tolist()
        print(f"  NULLのコード例：{null_codes}")

check_join(gdf, "総人口")
```

---

## GeoJSONとして書き出す

```python
# Leaflet.js用にWGS84に変換して書き出す
output_cols = ["N03_001", "N03_004", "N03_007",
               "総人口", "高齢化率", "人口密度", "geometry"]

gdf_out = gdf[output_cols].copy()
gdf_out = gdf_out.rename(columns={
    "N03_001": "pref",
    "N03_004": "city",
    "N03_007": "code",
    "総人口":   "population",
    "高齢化率": "aging_rate",
    "人口密度": "density"
})

# WGS84に変換してGeoJSONとして書き出し
gdf_out.to_crs(epsg=4326).to_file(
    "docs/data/japan.geojson",
    driver="GeoJSON"
)
print("GeoJSON出力完了")
```

---

[:material-arrow-right: やってみよう](practice.md)

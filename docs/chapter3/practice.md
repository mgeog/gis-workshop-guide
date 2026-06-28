# やってみよう

第3章で学んだGeoPandas・Matplotlib・ジョインを使って、再現可能な地図制作の一連の流れを体験します。

---

## 課題A　PythonでシェープファイルをGeoJSONに変換する（基礎）

```python
import geopandas as gpd

# シェープファイルを読み込んで確認する
gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")

print("件数:", len(gdf))
print("列名:", gdf.columns.tolist())
print("CRS:", gdf.crs)
print(gdf.head(3))
```

確認事項：

- [ ] `import geopandas` がエラーなく実行できる
- [ ] 件数・列名・CRS が表示された
- [ ] WGS84（EPSG:4326）に変換してGeoJSONを書き出した

---

## 課題B　コロプレス図を作って保存する（標準）

以下のスクリプトを `make_map.py` として保存し、実行して `output/population_map.png` を出力してください。

```python
import geopandas as gpd
import pandas as pd
import matplotlib.pyplot as plt
import japanize_matplotlib

# ── データ読み込み ──────────────────────────────────────
gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")
pop = pd.read_csv("data/population.csv", dtype={"地域コード": str})

# ── 前処理 ─────────────────────────────────────────────
pop["地域コード"] = pop["地域コード"].str.zfill(5)
gdf["N03_007"]   = gdf["N03_007"].str.zfill(5)
pop["総人口"]     = pd.to_numeric(pop["総人口"], errors="coerce")

# ── ジョイン ────────────────────────────────────────────
gdf = gdf.merge(pop, left_on="N03_007", right_on="地域コード", how="left")

# ── 面積・人口密度の計算 ────────────────────────────────
gdf_proj = gdf.to_crs(epsg=6677)
gdf["面積_km2"] = gdf_proj.geometry.area / 1e6
gdf["人口密度"] = gdf["総人口"] / gdf["面積_km2"]

# ── 地図を描く ──────────────────────────────────────────
fig, ax = plt.subplots(figsize=(10, 12))

gdf.plot(
    column="総人口",
    cmap="YlOrRd",
    scheme="natural_breaks",
    k=5,
    legend=True,
    legend_kwds={"title": "総人口（人）", "loc": "lower left", "fontsize": 8},
    ax=ax,
    missing_kwds={"color": "lightgrey", "label": "データなし"}
)

ax.set_title("市区町村別 総人口（2020年）", fontsize=16, pad=15)
ax.text(0.01, 0.01,
    "出典：国土数値情報（国土交通省）、令和2年国勢調査（総務省）\n分類：自然分類（Jenks）5クラス",
    transform=ax.transAxes, fontsize=7, color="grey", verticalalignment="bottom")
ax.axis("off")

plt.tight_layout()
plt.savefig("output/population_map.png", dpi=300, bbox_inches="tight")
print("完了：output/population_map.png")
```

確認事項：

- [ ] スクリプトがエラーなく完了した
- [ ] `output/population_map.png` が生成された
- [ ] 日本地図が人口で色分けされている
- [ ] 凡例・タイトルが表示されている

---

## 課題C　分類方法の比較図を作る（標準）

等間隔・分位数・自然分類の3つを横並びにした比較図を作り、考察を書いてください。

```python
fig, axes = plt.subplots(1, 3, figsize=(20, 10))

configs = [
    ("equal_interval", "等間隔"),
    ("quantiles",      "分位数"),
    ("natural_breaks", "自然分類（Jenks）"),
]

for ax, (scheme, label) in zip(axes, configs):
    gdf.plot(
        column="総人口",
        scheme=scheme, k=5,
        cmap="YlOrRd",
        legend=True,
        legend_kwds={"title": "総人口（人）", "fontsize": 8},
        ax=ax
    )
    ax.set_title(label, fontsize=14)
    ax.axis("off")

plt.suptitle("分類方法による地図の見え方の比較（総人口・2020年）", fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig("output/classification_comparison.png", dpi=200, bbox_inches="tight")
```

**考察：**（200字程度で記述）

- 3つの地図を見て、印象が最も異なる地域はどこか？
- 各分類方法が「地理的パターンを正確に表現できているか」という観点で評価するとどうか？
- 論文に使うとしたらどの分類方法を選ぶか？理由は？

---

## 課題D　高齢化率の地図を作る（発展）

```python
# 高齢化率を計算してコロプレス図を作る
gdf["高齢化率"] = gdf["65歳以上人口"] / gdf["総人口"] * 100

fig, ax = plt.subplots(figsize=(10, 12))
gdf.plot(
    column="高齢化率",
    cmap="Purples",           # 紫：高齢化のイメージ
    scheme="quantiles",       # 分位数
    k=5,
    legend=True,
    legend_kwds={"title": "高齢化率（%）"},
    ax=ax
)
ax.set_title("市区町村別 高齢化率（2020年）", fontsize=16)
ax.axis("off")
plt.tight_layout()
plt.savefig("output/aging_rate_map.png", dpi=300, bbox_inches="tight")
```

さらに、以下の問いに答えてください：

1. 高齢化率が最も高い市区町村・都道府県はどこか？
2. 高齢化率と人口密度の間に空間的な相関はあるか？
3. この地図を第4章のLeaflet.jsの地図に組み込むとしたら、どう変更するか？

---

## 課題E　都道府県単位に集計して地図を作る（発展）

```python
# dissolve で都道府県単位に集計
pref = gdf.dissolve(
    by="N03_001",
    aggfunc={"総人口": "sum", "65歳以上人口": "sum", "面積_km2": "sum"}
).reset_index()

pref["高齢化率"] = pref["65歳以上人口"] / pref["総人口"] * 100
pref["人口密度"] = pref["総人口"] / pref["面積_km2"]

fig, axes = plt.subplots(1, 2, figsize=(18, 10))

# 左：人口
pref.plot(column="総人口", cmap="YlOrRd", scheme="natural_breaks", k=5,
          legend=True, ax=axes[0])
axes[0].set_title("都道府県別 総人口", fontsize=14)
axes[0].axis("off")

# 右：高齢化率
pref.plot(column="高齢化率", cmap="Purples", scheme="natural_breaks", k=5,
          legend=True, ax=axes[1])
axes[1].set_title("都道府県別 高齢化率（%）", fontsize=14)
axes[1].axis("off")

plt.tight_layout()
plt.savefig("output/prefecture_comparison.png", dpi=200, bbox_inches="tight")
```

---

## 最終確認チェックリスト

- [ ] GeoPandasでシェープファイルを読み込める
- [ ] CSVをジョインして新しい列（高齢化率・人口密度）を計算できる
- [ ] Matplotlibでコロプレス図を描き、300dpiで保存できる
- [ ] `dissolve()` で都道府県単位に集計できる
- [ ] スクリプトを再実行すると同じ地図が再現されることを確認した
- [ ] GeoJSONに書き出して、第4章のLeaflet.jsで読み込める形にした

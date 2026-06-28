# 3-4　静的地図を描く

GeoPandasはMatplotlibと連携しており、`.plot()` メソッドで地図を描けます。ここでは基本的な描画から、論文・発表に使えるクオリティの地図まで段階的に学びます。

---

## 最もシンプルな地図

```python
import geopandas as gpd
import matplotlib.pyplot as plt

gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")

# 最小構成（確認用）
gdf.plot()
plt.show()
```

これだけで日本地図が表示されます。ただし色・サイズ・ラベルなどが未設定のため、発表には向きません。

---

## 日本語フォントの設定（最初に必ずやる）

Matplotlibはデフォルトで日本語を表示できません。`japanize-matplotlib` を使うと最も簡単に解決できます。

```python
import japanize_matplotlib   # インポートするだけでフォントが設定される
```

=== "Windows（japanize不使用）"
    ```python
    import matplotlib
    matplotlib.rcParams["font.family"] = "MS Gothic"
    ```

=== "macOS（japanize不使用）"
    ```python
    import matplotlib
    matplotlib.rcParams["font.family"] = "Hiragino Sans"
    ```

---

## コロプレス図の基本

```python
import geopandas as gpd
import pandas as pd
import matplotlib.pyplot as plt
import japanize_matplotlib

# ── 1. データ読み込みとジョイン ─────────────────────────────
gdf = gpd.read_file("data/N03-20_GML/N03-20_230101.shp", encoding="shift_jis")
pop = pd.read_csv("data/population.csv", dtype={"地域コード": str})
pop["地域コード"] = pop["地域コード"].str.zfill(5)
gdf["N03_007"]   = gdf["N03_007"].str.zfill(5)
gdf = gdf.merge(pop, left_on="N03_007", right_on="地域コード", how="left")

# ── 2. 地図を描く ─────────────────────────────────────────
fig, ax = plt.subplots(1, 1, figsize=(10, 12))

gdf.plot(
    column="総人口",              # 色分けする列
    cmap="YlOrRd",                # カラーマップ（黄→橙→赤）
    scheme="natural_breaks",      # 分類方法（自然分類）
    k=5,                          # クラス数
    legend=True,                  # 凡例を表示
    legend_kwds={
        "title": "総人口（人）",
        "loc": "lower left",
        "fontsize": 9
    },
    ax=ax,
    missing_kwds={"color": "lightgrey", "label": "データなし"}
)

# ── 3. タイトルと出典 ──────────────────────────────────────
ax.set_title("市区町村別 総人口（2020年）", fontsize=16, pad=15)
ax.text(
    0.01, 0.01,
    "出典：国土数値情報（国土交通省）、令和2年国勢調査（総務省）\n分類：自然分類（Jenks）5クラス",
    transform=ax.transAxes,
    fontsize=7,
    color="grey",
    verticalalignment="bottom"
)
ax.axis("off")   # 緯度経度の軸ラベルを非表示

plt.tight_layout()
plt.savefig("output/population_map.png", dpi=300, bbox_inches="tight")
print("保存完了：output/population_map.png")
plt.show()
```

---

## `.plot()` の主要パラメータ

| パラメータ | 型 | 説明 | 例 |
|---|---|---|---|
| `column` | str | 色分けする列名 | `"総人口"` |
| `cmap` | str | カラーマップ名 | `"YlOrRd"` `"Blues"` `"viridis"` |
| `scheme` | str | 分類方法 | `"natural_breaks"` `"quantiles"` `"equal_interval"` |
| `k` | int | クラス数 | `5` |
| `legend` | bool | 凡例の表示 | `True` |
| `legend_kwds` | dict | 凡例の設定 | `{"title": "人口", "loc": "lower left"}` |
| `ax` | Axes | 描画先のAxes | `ax` |
| `missing_kwds` | dict | NULLの色 | `{"color": "lightgrey"}` |
| `edgecolor` | str | 境界線の色 | `"white"` `"grey"` |
| `linewidth` | float | 境界線の太さ | `0.3` |
| `alpha` | float | 透明度（0〜1） | `0.8` |
| `vmin` / `vmax` | float | 色の値域を固定 | `vmin=0, vmax=500000` |

---

## よく使うカラーマップ

```python
# 逐次型（Sequential）：値の大小を表現
cmaps_sequential = ["YlOrRd", "Blues", "Greens", "Purples", "viridis", "plasma"]

# 発散型（Diverging）：正負・増減を表現（0を中心に両方向）
cmaps_diverging = ["RdBu", "RdYlGn", "coolwarm", "bwr"]

# 質的型（Qualitative）：カテゴリを表現（都道府県の区分など）
cmaps_qualitative = ["tab10", "Set1", "Paired"]
```

!!! tip "色覚多様性への配慮"
    `viridis` `cividis` `plasma` は色覚多様性のある方にも区別しやすいカラーマップです。論文・公開用の地図では積極的に使いましょう。赤と緑を組み合わせた `RdGn` などは避けてください。

---

## 複数の地図を並べる（比較）

```python
fig, axes = plt.subplots(1, 3, figsize=(18, 8))

configs = [
    ("equal_interval", "等間隔"),
    ("quantiles",      "分位数"),
    ("natural_breaks", "自然分類（Jenks）"),
]

for ax, (scheme, title) in zip(axes, configs):
    gdf.plot(
        column="総人口",
        scheme=scheme,
        k=5,
        cmap="YlOrRd",
        legend=True,
        legend_kwds={"title": "人口（人）", "fontsize": 7},
        ax=ax
    )
    ax.set_title(f"{title}\n（5クラス）", fontsize=12)
    ax.axis("off")

plt.suptitle("分類方法による地図の見え方の違い", fontsize=14, y=1.02)
plt.tight_layout()
plt.savefig("output/classification_comparison.png", dpi=200, bbox_inches="tight")
plt.show()
```

---

## 特定地域のズームアップ

```python
# 東京都の市区町村のみ
tokyo = gdf[gdf["N03_001"] == "東京都"].copy()

fig, ax = plt.subplots(figsize=(10, 10))
tokyo.plot(
    column="総人口",
    cmap="YlOrRd",
    scheme="natural_breaks",
    k=5,
    legend=True,
    edgecolor="white",
    linewidth=0.5,
    ax=ax
)
ax.set_title("東京都 市区町村別 総人口（2020年）", fontsize=14)
ax.axis("off")
plt.tight_layout()
plt.savefig("output/tokyo_population.png", dpi=300, bbox_inches="tight")
plt.show()
```

---

## 出力の解像度設定

```python
# 用途別の推奨設定
plt.savefig("output/map.png",
    dpi=300,                 # ← ここを変える
    bbox_inches="tight",    # 余白を最小化
    facecolor="white"       # 背景を白に
)
```

| 用途 | dpi | ファイルサイズ目安 |
|---|---|---|
| スライド・Web（閲覧用） | 96〜150 | 数百KB |
| 論文・学術雑誌 | **300** | 数MB |
| ポスター（A1以上） | 300〜600 | 10MB以上 |

---

[:material-arrow-right: 3-5　CSVとジョインする](join.md)

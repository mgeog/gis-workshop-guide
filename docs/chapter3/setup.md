# 3-2　環境構築

PythonとGIS系ライブラリをインストールします。GIS系ライブラリは依存関係が複雑なため、**conda（Miniconda）** を使うのが最も確実です。pipだけではGDALやFionaのインストールに失敗しやすいです。

---

## conda仮想環境の概念

![conda仮想環境の概念](../images/chapter3/conda_env.svg)

---

## condaとpipの違い

| | conda | pip |
|---|---|---|
| インストールできるもの | Pythonパッケージ ＋ C言語ライブラリ | Pythonパッケージのみ |
| GIS系との相性 | ◎（GDAL・Proj・Fionaを自動解決） | △（GDALのビルドに失敗しやすい） |
| 仮想環境の管理 | 組み込みで管理できる | venv・virtualenvが別途必要 |
| バイナリパッケージ | 事前ビルド済みのバイナリを提供 | ソースからビルドが必要な場合あり |

**GeoJSON/Shapefile の読み書きには GDAL（C言語製）が必要。** condaなら `conda install geopandas` の1コマンドでGDALごとインストールできます。

---

## インストール手順

### Step 1：Minicondaをインストールする

[https://docs.anaconda.com/miniconda/](https://docs.anaconda.com/miniconda/) から自分のOSに合ったインストーラーをダウンロードします。

!!! tip "AnacondaよりMinicondaを推奨"
    Anacondaは多くのパッケージが最初から入っていて重い（約3GB）。Minicondaは最小構成（約400MB）で、必要なものを後から追加します。

=== "Windows"
    1. `Miniconda3-latest-Windows-x86_64.exe` をダウンロード
    2. ダブルクリックして実行
    3. 「Just Me」を選択（推奨）
    4. **「Add Miniconda3 to my PATH environment variable」にチェックを入れる**（重要）
    5. インストール完了後、スタートメニューから「Anaconda Prompt (Miniconda3)」を開く

    <!-- screenshot: Minicondaインストーラーの「Add to PATH」オプション画面 -->
    !!! info "📸 スクリーンショット挿入位置"
        **図：Minicondaインストーラー（「Add to PATH」にチェックを入れる箇所を赤枠で示す）**

=== "macOS"
    1. `Miniconda3-latest-MacOSX-arm64.sh`（Apple Silicon）または `x86_64.sh`（Intel）をダウンロード
    2. ターミナルで実行：
    ```bash
    bash ~/Downloads/Miniconda3-latest-MacOSX-arm64.sh
    ```
    3. ライセンス同意 → インストール先を確認 → `yes` で初期化
    4. ターミナルを再起動

=== "Linux（Ubuntu）"
    ```bash
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    bash Miniconda3-latest-Linux-x86_64.sh
    # ライセンス確認後、インストール先を確認して進む
    source ~/.bashrc
    ```

### Step 2：インストールを確認する

```bash
conda --version
# → conda 24.x.x などが表示されれば成功
```

### Step 3：GIS用の仮想環境を作る

```bash
conda create -n gis python=3.11
```

`gis` という名前の仮想環境を作成します。数分かかります。

```
Proceed ([y]/n)? y   ← yを入力してEnter
```

### Step 4：仮想環境を有効化する

```bash
conda activate gis
```

プロンプトの先頭が `(gis)` に変わります。

```
(base) user@machine:~$    ← 有効化前
(gis)  user@machine:~$    ← 有効化後
```

!!! warning "作業前は必ず conda activate gis を実行する"
    ターミナルを新しく開くたびに `base` 環境に戻ります。Pythonを使う前に必ず `conda activate gis` を実行してください。

### Step 5：ライブラリをインストールする

```bash
conda install -c conda-forge geopandas matplotlib jupyter japanize-matplotlib
```

`-c conda-forge` は「conda-forgeチャンネルから取得する」という意味です。GIS系ライブラリはconda-forgeで管理されているものが最新です。

インストールには数分〜10分程度かかります。

### Step 6：インストールを確認する

```bash
python -c "import geopandas; print('geopandas:', geopandas.__version__)"
python -c "import matplotlib; print('matplotlib:', matplotlib.__version__)"
```

バージョン番号が表示されれば成功です。

---

## コードエディタの設定

### VS Code（推奨）

[https://code.visualstudio.com/](https://code.visualstudio.com/) からインストール後、以下の拡張機能を追加します。

| 拡張機能 | 用途 |
|---|---|
| Python（Microsoft製） | Pythonのコード補完・デバッグ・実行 |
| Pylance | 型ヒント・コード解析 |
| Jupyter | Notebookをエディタ内で実行 |

**仮想環境の選択：**

1. VS Codeでフォルダを開く
2. コマンドパレット（`Ctrl+Shift+P` / `Cmd+Shift+P`）→「Python: Select Interpreter」
3. `conda: gis` 環境を選択

<!-- screenshot: VS CodeでPython Interpreterを選択している画面 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：VS Codeの「Python: Select Interpreter」でconda gis環境を選択している画面**

### Jupyter Notebook

```bash
# gis環境が有効な状態で
jupyter notebook
```

ブラウザが開き、Jupyterのファイル一覧が表示されます。「New」→「Python 3 (ipykernel)」で新しいノートブックを作成します。

<!-- screenshot: Jupyter Notebookのダッシュボード画面 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：Jupyter Notebookの起動後画面（新規ノートブック作成ボタンの箇所を赤枠で示す）**

---

## フォルダ構成の確認

作業を始める前に、以下の構成を作っておきます。

```
my-gis-python/
├── data/
│   ├── N03-20_GML/        ← シェープファイル
│   └── population.csv     ← e-Statからダウンロードした統計CSV
├── output/                ← PNGの出力先
└── map_analysis.py        ← または map_analysis.ipynb
```

---

## よくあるエラーと対処

**`conda: command not found`**

→ PATHが通っていません。Windowsなら「Anaconda Prompt」から実行してください。macOS/Linuxならターミナルを再起動してください。

**`ModuleNotFoundError: No module named 'geopandas'`**

→ 仮想環境が有効化されていません。`conda activate gis` を実行してから再試行してください。

**`PackagesNotFoundError: The following packages are not available from current channels`**

→ `-c conda-forge` を付け忘れています。チャンネルを指定して再実行してください。

**インストール中に `Solving environment: failed` が続く**

→ 時間のかかる依存関係の解決です。数分待ってください。それでも続く場合は `conda install -n gis -c conda-forge mamba` でmambaをインストールし、`mamba install -n gis -c conda-forge geopandas` で再試行すると高速化されます。

---

[:material-arrow-right: 3-3　GeoPandasでデータを読む](geopandas.md)

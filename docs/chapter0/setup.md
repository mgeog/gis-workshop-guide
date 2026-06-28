# 環境準備

第1章を始める前に必要なソフトウェアをインストールします。第1〜2章はQGISだけあれば進められます。Python・Git は第3章・第5章で必要になります。

---

## 第1〜2章に必要なもの

### QGIS

[https://qgis.org/ja/site/](https://qgis.org/ja/site/) からダウンロードします。**Long Term Release（LTR）** 版を選んでください。

詳しいインストール手順は [1-1　インストール](../chapter1/install.md) を参照してください。

---

## 第3章に必要なもの

### Miniconda（Python環境）

[https://docs.anaconda.com/miniconda/](https://docs.anaconda.com/miniconda/) からダウンロードします。

インストール後、以下のコマンドでGIS用の仮想環境を作ります。

```bash
conda create -n gis python=3.11
conda activate gis
conda install -c conda-forge geopandas matplotlib jupyter
```

詳しい手順は [3-2　環境構築](../chapter3/setup.md) を参照してください。

### VS Code（コードエディタ）

[https://code.visualstudio.com/](https://code.visualstudio.com/) からダウンロードします。拡張機能「Python」（Microsoft製）を追加してください。

---

## 第5章に必要なもの

### Git

[https://git-scm.com/](https://git-scm.com/) からダウンロードします。

```bash
# インストール確認
git --version
```

### GitHubアカウント

[https://github.com/](https://github.com/) でアカウントを作成します。ユーザー名がURLの一部になるため、慎重に選んでください。

---

## インストール確認チェックリスト

第1章を始める前に以下を確認してください。

- [ ] QGISが起動する
- [ ] （第3章以降）`python --version` でバージョンが表示される
- [ ] （第3章以降）`import geopandas` がエラーなく実行できる
- [ ] （第5章以降）`git --version` でバージョンが表示される
- [ ] （第5章以降）GitHubアカウントを作成した

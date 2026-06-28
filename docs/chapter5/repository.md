# 5-2　リポジトリを作る

GitHubにリポジトリを作成し、ローカルのプロジェクトをアップロードします。

---

## GitHubアカウントの作成

[https://github.com/](https://github.com/) にアクセスして「Sign up」からアカウントを作成します。

!!! tip "ユーザー名は慎重に選ぶ"
    GitHub PagesのURLは `https://ユーザー名.github.io/リポジトリ名/` になります。ユーザー名は本名・研究者としての名前・ニックネームなど、将来的に変えなくて済むものを選んでください。

<!-- screenshot: GitHubのサインアップページ -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHubのサインアップページ（ユーザー名入力欄を赤枠で示す）**

---

## リポジトリの新規作成

1. GitHubにサインインし、右上の「＋」→「New repository」をクリック

<!-- screenshot: GitHubのリポジトリ作成ページ -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHubの「New repository」ページ（各設定項目が見えている状態）**

2. 以下を設定：

| 項目 | 設定値 | 説明 |
|---|---|---|
| Repository name | `japan-population-map` | URLの一部になる。英小文字・ハイフン推奨 |
| Description | 任意 | リポジトリの説明（後から変更可） |
| Public / Private | **Public** | GitHub Pagesの無料公開はPublicのみ |
| Initialize with README | チェックしない | 手動で追加するため |
| Add .gitignore | Node / Python など | 必要に応じて |

3. 「Create repository」をクリック

---

## ローカルとGitHubを接続する

リポジトリを作成するとセットアップ手順が表示されます。「…or push an existing repository from the command line」の手順を使います。

```bash
# ① プロジェクトフォルダに移動
cd my-map

# ② Gitを初期化してコミット
git init
git add .
git commit -m "initial commit"

# ③ ブランチ名を main に統一（GitHubのデフォルトに合わせる）
git branch -M main

# ④ GitHub リポジトリを「origin」という名前で登録
git remote add origin https://github.com/ユーザー名/japan-population-map.git

# ⑤ GitHubにプッシュ
git push -u origin main
```

`-u origin main` は「`origin/main` を追跡ブランチとして設定する」という意味です。次回からは `git push` だけで済みます。

<!-- screenshot: git pushが成功した後のターミナル出力 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：`git push -u origin main` が成功したターミナル出力**

---

## Personal Access Token（PAT）の設定

2021年以降、GitHubへのpushにはパスワードの代わりに **Personal Access Token** が必要です。

### PATの作成

1. GitHub 右上アイコン →「Settings」
2. 左メニュー最下部「Developer settings」→「Personal access tokens」→「Tokens (classic)」
3. 「Generate new token (classic)」

<!-- screenshot: PATの生成ページ -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHub PATの生成ページ（名前・有効期限・スコープの設定箇所を示す）**

4. 以下を設定：
    - **Note：** `git-push-token`（任意の名前）
    - **Expiration：** `90 days`（または `No expiration`）
    - **Select scopes：** `repo` にチェック（リポジトリの読み書きに必要）

5. 「Generate token」→ **表示されたトークンをコピー**

!!! danger "トークンはページを閉じると二度と表示されない"
    生成直後に必ずコピーして、パスワードマネージャーやメモ帳に保存してください。

### PATの使い方

```
git push コマンドを実行すると：
Username for 'https://github.com': ユーザー名
Password for 'https://ユーザー名@github.com': ← ここにPATを貼り付ける
```

### 資格情報の保存（毎回入力を省略する）

=== "Windows"
    Windowsの資格情報マネージャーに自動保存されます。一度入力すれば次回から不要。

=== "macOS"
    ```bash
    git config --global credential.helper osxkeychain
    ```

=== "Linux"
    ```bash
    git config --global credential.helper store
    # ← ~/.git-credentials にプレーンテキストで保存されるため注意
    ```

---

## GitHubでリポジトリを確認する

pushが成功したら、GitHubのリポジトリページでファイルが表示されているか確認します。

<!-- screenshot: GitHubのリポジトリページ（ファイルが表示されている状態） -->
!!! info "📸 スクリーンショット挿入位置"
    **図：GitHubのリポジトリページ（index.html・data/japan.geojsonなどのファイルが見えている状態）**

---

## プロジェクトの推奨フォルダ構成

```
japan-population-map/          ← リポジトリのルート
├── .gitignore                 ← Gitに無視させるファイルのリスト
├── README.md                  ← プロジェクトの説明（次節で書く）
├── docs/                      ← GitHub Pagesの公開フォルダ
│   ├── index.html             ← 地図のメインページ
│   └── data/
│       └── japan.geojson      ← GeoJSONデータ
├── scripts/                   ← データ処理のPythonスクリプト
│   └── make_geojson.py
└── data/                      ← 元データ（.gitignoreで管理外に）
    ├── N03-20_GML/
    └── population.csv
```

`docs/` フォルダを使う構成にすると、ソースコード（`scripts/`・`data/`）とWeb公開ファイル（`docs/`）を同じリポジトリで管理できます。GitHub PagesはSourceを `/docs` に設定します。

---

[:material-arrow-right: 5-3　GitHub Pagesで公開する](deploy.md)

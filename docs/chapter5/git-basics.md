# 5-1　GitとGitHubの基礎

**Git** はファイルの変更履歴を管理するバージョン管理システムです。**GitHub** はGitのリポジトリをクラウドで管理・公開するサービスです。この2つは別物ですが、セットで使います。

---

## なぜバージョン管理が必要か

```
❌ バージョン管理なし（よくある状況）：
  index.html
  index_old.html
  index_修正版.html
  index_最終.html
  index_最終2.html
  index_最終_提出用.html   ← どれが本当の最終版？

✅ Gitを使う：
  index.html           ← 常に最新版
  （履歴は Git が管理）
```

Gitを使うと変更履歴が自動で記録されるため、ファイル名でバージョンを管理する必要がなくなります。「3日前の状態に戻したい」「どこを変更したか確認したい」という場面で威力を発揮します。

---

## Gitの4つの領域

![Gitの操作フロー](../images/chapter5/git_flow.svg)

| 領域 | 場所 | 役割 |
|---|---|---|
| 作業ディレクトリ | ローカル | 実際にファイルを編集する場所 |
| ステージ（Index） | ローカル | コミット待ちの変更を一時置きする場所 |
| ローカルリポジトリ | ローカル | コミット履歴が積み重なる場所 |
| リモートリポジトリ | GitHub | ネット上のバックアップ・公開場所 |

---

## Gitのインストール

=== "Windows"

    [https://git-scm.com/](https://git-scm.com/) からインストーラーをダウンロードして実行します。インストール後、「Git Bash」というターミナルが使えるようになります。

    <!-- screenshot: git-scm.comのダウンロードページ -->
    !!! info "📸 スクリーンショット挿入位置"
        **図：git-scm.comのトップページ（Downloadボタンを赤枠で示す）**

    !!! tip "インストールオプション"
        基本的にすべてデフォルトのまま進んで問題ありません。「Adjusting your PATH environment」では「Git from the command line and also from 3rd-party software」を選択してください。

=== "macOS"

    ターミナルで以下を実行します。

    ```bash
    git --version
    ```

    初回実行時にコマンドラインツールのインストールを促すダイアログが出ます。またはHomebrew経由でインストールできます：

    ```bash
    brew install git
    ```

=== "Linux（Ubuntu）"

    ```bash
    sudo apt update && sudo apt install git
    ```

### インストール確認

```bash
git --version
# → git version 2.x.x
```

---

## 初期設定（最初に1回だけ）

Gitにユーザー名とメールアドレスを登録します。コミット履歴に記録されます。

```bash
git config --global user.name  "Yamada Mi"
git config --global user.email "mi@example.com"

# 設定を確認
git config --list
```

---

## 基本コマンド一覧

| コマンド | 意味 | 場面 |
|---|---|---|
| `git init` | リポジトリを初期化 | 新規プロジェクトの開始時に1回 |
| `git status` | 現在の状態を確認 | いつでも・こまめに |
| `git add ファイル名` | 指定ファイルをステージに追加 | コミット前 |
| `git add .` | 全変更をステージに追加 | コミット前 |
| `git commit -m "メッセージ"` | ステージの内容をリポジトリに記録 | 意味のある変更がまとまったとき |
| `git log --oneline` | コミット履歴を確認 | 履歴を見たいとき |
| `git push origin main` | GitHubに送る | ローカルが更新されたとき |
| `git pull origin main` | GitHubから取得 | 他の環境と同期するとき |
| `git diff` | 未ステージの差分を確認 | 変更内容を確認したいとき |

---

## 実際の操作の流れ

```bash
# ① プロジェクトフォルダに移動
cd my-map

# ② Gitを初期化（一度だけ）
git init
# → Initialized empty Git repository in .git/

# ③ 全ファイルをステージに追加
git add .

# ④ 現在の状態を確認
git status
# → Changes to be committed: index.html, data/japan.geojson ...

# ⑤ コミット
git commit -m "initial commit: 市区町村別人口地図の初期版"
# → [main (root-commit) a3f1c2d] initial commit: ...

# ─── ファイルを編集した後 ───

# ⑥ 何が変わったか確認
git diff
git status

# ⑦ 変更をステージに追加してコミット
git add index.html
git commit -m "凡例のカラーパレットをYlOrRdに変更"

# ⑧ 履歴を確認
git log --oneline
# → 9c2b1a0 凡例のカラーパレットをYlOrRdに変更
# → a3f1c2d initial commit: 市区町村別人口地図の初期版
```

<!-- screenshot: ターミナルでgit log --onelineを実行した結果 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：ターミナルで `git log --oneline` を実行したときの出力（コミット履歴が表示されている）**

---

## コミットメッセージの書き方

コミットメッセージは「将来の自分と共同研究者への説明文」です。

```bash
# ✅ 良い例：何を・なぜ変えたかがわかる
git commit -m "凡例のカラーパレットをYlOrRdに変更（GreensはNULL値と混同しやすいため）"
git commit -m "高齢化率の計算式を修正（65歳以上÷総人口→65歳以上÷全年齢合計に変更）"
git commit -m "GeoJSONをsimplify(0.001)で簡略化（15MB→1.2MBに削減）"

# ❌ 悪い例：変更内容がわからない
git commit -m "修正"
git commit -m "update"
git commit -m "fix bug"
```

---

## .gitignore：Gitに追跡させないファイル

大きなデータファイル・一時ファイル・パスワードなどはGitで管理しません。`.gitignore` ファイルに書いておくと自動で無視されます。

```bash
# .gitignore の例
*.zip          # 圧縮ファイル
*.csv          # 元データのCSV（GitHubのサイズ制限があるため）
*.shp          # シェープファイル（大きい場合）
*.dbf
__pycache__/   # Pythonの一時ファイル
.DS_Store      # macOSの隠しファイル
```

---

[:material-arrow-right: 5-2　リポジトリを作る](repository.md)

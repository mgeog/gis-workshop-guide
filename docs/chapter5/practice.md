# やってみよう

第4章で作ったLeaflet.jsの地図を、この章でGitHubにアップして公開します。完成したURLを共有するだけで誰でも地図を見られるようになります。

---

## 課題A　GitHubにプッシュする（基礎）

### 事前確認

- [ ] `git --version` でGitがインストールされている
- [ ] `git config user.name` でユーザー名が設定されている
- [ ] GitHubアカウントを作成した
- [ ] Personal Access Token（PAT）を作成してコピーした

### 手順

```bash
cd my-map            # プロジェクトフォルダに移動

git init             # Gitを初期化
git add .            # 全ファイルをステージに追加
git status           # 何が追加されるか確認
git commit -m "initial commit: 市区町村別人口地図"

git branch -M main
git remote add origin https://github.com/ユーザー名/リポジトリ名.git
git push -u origin main
# → Username: ユーザー名
# → Password: ← PATを貼り付ける
```

確認：GitHubのリポジトリページを開いて `index.html` が表示されていればOK。

<!-- screenshot: プッシュ後のGitHubリポジトリページ -->
!!! info "📸 スクリーンショット挿入位置"
    **図：プッシュ後のGitHubリポジトリページ（index.html・data/フォルダが見えている）**

---

## 課題B　GitHub Pagesで公開する（基礎）

1. リポジトリの「Settings」→「Pages」を開く
2. Source: `Deploy from a branch` / Branch: `main` / Folder: `/ (root)` または `/docs`
3. 「Save」をクリック
4. 3〜5分後にURLが発行される → アクセスして確認

確認事項：

- [ ] 地図（ベースマップ）が表示される
- [ ] GeoJSONのポリゴンが表示される
- [ ] ポリゴンをクリックするとポップアップが表示される
- [ ] スマートフォンのブラウザでも表示できる
- [ ] URLを一人に送って確認してもらう

---

## 課題C　READMEを書いてリポジトリを完成させる（標準）

以下の要素をすべて含むREADMEを書いて、リポジトリにpushしてください。

**必須項目：**

- [ ] プロジェクトのタイトル（見出し1）
- [ ] 1〜2文の概要説明
- [ ] 公開URLへのリンク（`**🗺 公開URL：** https://...`）
- [ ] スクリーンショット（`images/screenshot.png`）
- [ ] 使用データの表（データ名・年次・取得元URL・取得日）
- [ ] 使用技術（Leaflet.jsのバージョン・Pythonライブラリ）
- [ ] ライセンス記述

```bash
# README.md と images/ を追加してpush
git add README.md images/
git commit -m "READMEとスクリーンショットを追加"
git push origin main
```

---

## 課題D　継続的に改善してコミット履歴を積む（発展）

以下の改善を1つ以上実施し、それぞれ意味のあるコミットメッセージでコミットしてください。目標は3コミット以上の履歴を作ること。

**改善アイデア：**

- 凡例のデザインを改善する（フォント・余白・タイトル）
- ポップアップに表示する情報を追加する（面積・人口密度など）
- ベースマップを淡色地図に変更する（`pale` タイル）
- タイトルコントロールを追加する
- モバイル表示を改善する（フォントサイズ・パディング）

```bash
# 改善後
git add .
git commit -m "凡例を改善：タイトル追加・出典を小さくした"
git push origin main
```

最後に `git log --oneline` を実行して、コミット履歴が積み重なっていることを確認してください。

```
$ git log --oneline
f3a2c1b 凡例を改善：タイトル追加・出典を小さくした
9d4e7f2 ポップアップに面積を追加
3b1a8c0 READMEとスクリーンショットを追加
a0c5f2d initial commit: 市区町村別人口地図
```

<!-- screenshot: git log --onelineで複数のコミットが積み重なっている状態 -->
!!! info "📸 スクリーンショット挿入位置"
    **図：`git log --oneline` で4つ以上のコミット履歴が表示されている状態**

---

## 指南書を終えて

この指南書で学んだことを振り返ります。

| 章 | 習得したこと | 使ったツール |
|---|---|---|
| 第1章 | GISデータの読み込み・色分け・地図出力 | QGIS / ArcGIS Pro |
| 第2章 | ベクタ・ラスタ・CRS・投影法・ジョイン | QGIS |
| 第3章 | PythonによるGISデータ処理・静的地図の作成 | Python / GeoPandas |
| 第4章 | Leaflet.jsによるインタラクティブWeb地図 | HTML / JS |
| 第5章 | GitとGitHubによる公開・バージョン管理 | Git / GitHub |

### 次のステップ

付録「[次のステップ](../appendix/next-steps.md)」では、空間統計・リモートセンシング・高度な可視化ライブラリなど、この指南書の先にある学習の道筋を案内しています。

!!! tip "作ったものは積み上げの資産になる"
    GitHubに公開したリポジトリは、研究者・教員・エンジニアとしてのポートフォリオになります。コミットが積み重なっていくことで、自分のGISスキルの成長が可視化されます。指南書の課題が終わっても、ぜひ自分の研究テーマでGISを使い続けてください。

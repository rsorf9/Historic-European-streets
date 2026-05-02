# European Old Town - 3D Viewer

ヨーロッパ風旧市街のポリゴン3Dシーンをブラウザで閲覧できるビューワー。
スマホ・PC・タブレットで動作し、対応端末ではAR表示も可能。

## デモ

GitHub Pagesで公開後、以下のURLで閲覧できます:

```
https://<あなたのGitHubユーザー名>.github.io/<リポジトリ名>/
```

## 機能

- 360°回転ビュー(マウスドラッグ / タッチスワイプ)
- ピンチ・ホイールでのズーム
- 自動回転 ON/OFF
- 視点リセット / 真上からのビュー
- AR表示(iOS/Android対応端末)

## セットアップ手順

### 1. GitHub にリポジトリを作る

1. <https://github.com/new> にアクセス
2. リポジトリ名を入力(例: `oldtown-viewer`)
3. **Public** を選択(GitHub Pagesを使うため)
4. 「Create repository」

### 2. ファイルをアップロード

リポジトリ作成後、以下の2ファイルをアップロード:

- `index.html` (このリポジトリのHTML)
- `european_oldtown.glb` (Blenderでエクスポートした3Dモデル)

ブラウザでリポジトリを開き、「Add file」→「Upload files」からドラッグ&ドロップで追加できます。

### 3. GitHub Pages を有効化

1. リポジトリの「Settings」タブを開く
2. 左メニューの「Pages」を選択
3. 「Source」を **Deploy from a branch** に設定
4. 「Branch」を `main`(または `master`)、フォルダを `/ (root)` に設定
5. 「Save」

数十秒〜数分待つと、上部に公開URLが表示されます。

### 4. 確認

公開URLにアクセスすれば、街並みがブラウザ上で表示されます。スマホで開けば、対応端末ではARボタンから実物大表示も可能です。

## ファイル構成

```
.
├── index.html              ビューワー本体
├── european_oldtown.glb    3Dモデル(別途アップロード)
└── README.md               このファイル
```

## カスタマイズ

`index.html` 内の以下の値を変更することで挙動を調整できます:

- `camera-orbit="45deg 65deg 35m"` — 初期カメラ位置(角度・角度・距離)
- `rotation-per-second="20deg"` — 自動回転の速度
- `exposure="1.1"` — 明るさ
- `shadow-intensity="1"` — 影の強さ

## 技術

- [Google `<model-viewer>`](https://modelviewer.dev/) (Apache License 2.0)
- glTF 2.0 / GLB 形式

## モデル情報

Blenderで構築したローポリ3Dシーン。
- 教会(尖塔・ステンドグラス・薔薇窓付き)
- 中央の噴水
- 43棟のヨーロッパ風住宅(ハーフティンバー造を含む)
- 12本の街灯と25本の樹木
- 石畳の広場と街路

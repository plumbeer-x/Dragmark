# DragMark - Add Watermark

<img src="icon-192.png" width="96" alt="DragMark icon">

ブラウザだけで動く透かし入れツールです。 / A watermark tool that runs entirely in your browser.

**▶ [ブラウザで使う / Use it in your browser](https://plumbeer-x.github.io/Dragmark/)**（インストール不要 / no installation needed）

## 日本語

### 概要

画像を読み込んで、透かしをドラッグで配置し、拡大縮小・回転して書き出せます。画像はサーバーに送信されず、すべてお使いの端末内で処理されます。

### できること

- ドラッグで透かしを配置、四隅のハンドルで拡大縮小、上の丸ハンドルで回転
- タイル（繰り返し）配置
- ブレンドモード
- PNG / JPG / WebP で一括書き出し
- 日本語 / English 切替

### 使い方

`index.html`（または `dragmark.html`）をブラウザで開くだけです。インストールは不要です。

### デスクトップにアプリみたいに置く（Windows）

HTMLファイル自体のアイコンは、Windowsでは個別に変えられません。ブラウザのアイコンがそのまま表示されます。でも、ショートカットを作ればアイコンを自由に変えられます。

1. `dragmark.html` と `icon-ShortCut.ico` を同じフォルダに入れて置く（後で動かさない場所がおすすめ）
2. `dragmark.html` を右クリック →「その他のオプションを表示」→「送る」→「デスクトップ（ショートカットを作成）」
3. デスクトップのショートカットを右クリック →「プロパティ」→「ショートカット」タブ →「アイコンの変更」
4.「参照」で `icon-ShortCut.ico` を選んで「開く」→ OK → 適用
5. ショートカットの名前を「DragMark」に変える

元のHTMLを移動するとショートカットが切れるのと、`icon-ShortCut.ico` を消すとアイコンが戻ることがあるので、2つのファイルはセットで置いたままにしてください。

### 利用条件

- 自由に使ってください。自分の利用範囲でカスタマイズ（改変）も自由です。
- **再配布は禁止です。** 改変後のものも含め、販売・無償配布・他のサイトやリポジトリへの掲載など、第三者へ渡す行為はできません。
- 著作権は作者に帰属します。

## English

### Overview

Load an image, drag your watermark into place, resize and rotate it, then export. Images are never uploaded — everything is processed locally on your device.

### Features

- Drag to position, corner handles to resize, top round handle to rotate
- Tile (repeat) placement
- Blend modes
- Batch export as PNG / JPG / WebP
- Japanese / English UI

### Usage

Just open `index.html` (or `dragmark.html`) in your browser. No installation needed.

### Putting it on your desktop like an app (Windows)

Windows does not let you change the icon of an HTML file itself — it always shows your browser's icon. But you can change the icon of a shortcut.

1. Put `dragmark.html` and `icon-ShortCut.ico` in the same folder (somewhere you will not move later)
2. Right-click `dragmark.html` → "Show more options" → "Send to" → "Desktop (create shortcut)"
3. Right-click the desktop shortcut → "Properties" → "Shortcut" tab → "Change Icon"
4. Click "Browse", select `icon-ShortCut.ico`, then Open → OK → Apply
5. Rename the shortcut to "DragMark"

Note: moving the original HTML file will break the shortcut, and deleting `icon-ShortCut.ico` may make the icon revert, so keep the two files together.

### Terms of Use

- You are free to use DragMark and to customize (modify) it for your own use.
- **Redistribution is prohibited.** This applies to modified versions as well: you may not sell, give away, or host copies of DragMark (original or modified) for third parties.
- Copyright remains with the author.

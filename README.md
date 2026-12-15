# ms-dlp

TurboWarpなどでHTML化したScratchゲーム（`.mod` / `.pak` ファイル）を、ブラウザ上で直接読み込んで起動できる軽量ローカルランチャーです。

## ランチャー用コード（Data URL）

右上のコピーボタンからコードをすべてコピーし、ブラウザのアドレスバー（URL欄）に貼り付けて開いてください。

```text
data:text/html;charset=utf-8,%3C%21DOCTYPE%20html%3E%3Chtml%3E%3Chead%3E%3Cmeta%20charset%3D%22utf-8%22%3E%3Ctitle%3EModule%20Loader%3C/title%3E%3Cstyle%3Ebody%7Bmargin%3A0%3Bbackground%3A%23111%3Bcolor%3A%23fff%3Bfont-family%3Asans-serif%3Bdisplay%3Aflex%3Balign-items%3Acenter%3Bjustify-content%3Acenter%3Bheight%3A100vh%7D.btn%7Bbackground%3A%234caf50%3Bcolor%3A%23fff%3Bcursor%3Apointer%3Bpadding%3A16px%2028px%3Bfont-size%3A16px%3Bborder-radius%3A8px%3Bborder%3Anone%3Bfont-weight%3Abold%7D.btn%3Ahover%7Bbackground%3A%2345a049%7D%3C/style%3E%3C/head%3E%3Cbody%3E%3Cinput%20type%3D%22file%22%20id%3D%22f%22%20style%3D%22display%3Anone%22%3E%3Cbutton%20type%3D%22button%22%20class%3D%22btn%22%20id%3D%22sel%22%3ESelect%20.pak.mod%20%26%20Play%3C/button%3E%3Cscript%3Econst%20f%3Ddocument.getElementById%28%27f%27%29%3Bdocument.getElementById%28%27sel%27%29.onclick%3D%28%29%3D%3Ef.click%28%29%3Bf.onchange%3Dasync%28%29%3D%3E%7Bif%28f.files%5B0%5D%29%7Bconst%20h%3Dawait%20f.files%5B0%5D.text%28%29%3Bdocument.open%28%29%3Bdocument.write%28h%29%3Bdocument.close%28%29%7D%7D%3B%3C/script%3E%3C/body%3E%3C/html%3E
```

## ゲームデータ（`.mod`）のダウンロード方法

配布されているゲームデータは以下のReleasesページから入手できます。

1. [Releases（dlp-module）](https://github.com/minax2036-beep/ms-dlp/releases/tag/dlp-module) を開きます。
2. 「Assets」の一覧にある、末尾が **`.mod`** で終わるファイルをクリックしてダウンロードします。

## 使い方（ゲームの起動手順）

1. 上記のランチャー用コードをコピーして、ブラウザの新しいタブのURL欄に貼り付けて開きます。
2. 画面中央に表示される **`Select .pak.mod & Play`** ボタンを押します。
3. ダウンロードした `.mod`（または `.pak`）ファイルを選択すると、ゲームが起動します。

## 自作ゲームの作り方

### 基本の作り方
1. ゲームのHTMLファイルを作成します。
2. ファイルの拡張子（`.html`）を **`.mod`** に変更します（例：`game.html` → `game.mod`）。

### Scratch作品の変換方法
1. 作品を **TurboWarp** で開きます。
2. メニューの「ファイル」＞「パッケージ化（Package）」を開き、**HTML形式** で書き出します。
3. 書き出したファイルの拡張子を **`.mod`** に変更します。

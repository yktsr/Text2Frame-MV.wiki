# Visual Studio Code 拡張

**日本語 | [English](VS-Code-Extension-en)**

プラグインコマンドを作らなくても、テキストエディタ [Visual Studio Code](https://code.visualstudio.com) の上から
ボタンひとつで反映・取り出しができます。

拡張の名前は **Text2Frame Language Support** です。

- マーケットプレイス: https://marketplace.visualstudio.com/items?itemName=yktsr.text2frame-language-support

![./vscode.png](https://raw.githubusercontent.com/yktsr/Text2Frame-MV/master/vscode.png)

## できること

- **ボタンひとつで反映・取り出し。** ツクールを起動してテストプレイする必要がありません。
- **文法のハイライトと補完。** タグの綴り間違いがその場で分かります。
- **保存したら自動で反映。** テキストを保存するたびにゲームへ反映できます。
- プラグインコマンド・CLI と**同じ `.t2f-base`** を使うので、混ぜて使えます。

## 導入

1. Visual Studio Code の拡張機能ビュー（`Ctrl`/`Cmd` + `Shift` + `X`）を開く。
2. `Text2Frame` で検索してインストールする。
3. RPGツクールのプロジェクトフォルダ（`data` や `img` があるところ）を VS Code で開く。

`Text2Frame.js` / `Frame2Text.js` は拡張に同梱されているので、別途用意する必要はありません。

## コマンド

コマンドパレット（`Ctrl`/`Cmd` + `Shift` + `P`）から実行できます。

| コマンド | 内容 |
| --- | --- |
| ゲームに反映(このファイル) | 開いているテキストをゲームへ反映する |
| ゲームに反映(すべて) | `text2frame.textBaseDir` で指定したフォルダ以下をまとめて反映する |
| ゲームから取り出す(このファイル) | 開いているテキストに対応するイベントを取り出す |
| ゲームから取り出す(すべて) | すべてのイベント・コモンイベントを取り出す |
| 全部取り直す(上書き) | ゲームの内容でテキストを全て置き換える |
| 保存時に自動でゲームに反映する | 保存のたびに反映するかを切り替える |
| 会話のみ書き出し | 「文章の表示」だけを抜き出して書き出す |
| コンパイル結果を表示 | テキストがどのイベントコマンドになるかを確認する |

「ゲームに反映」「ゲームから取り出す」の既定は**統合(merge)**です。

「ゲームに反映(このファイル)」「保存時に自動でゲームに反映する」「ゲームに反映(すべて)」の対象になるのは、先頭に見出し（`---` で囲まれた取り込み先の情報）があるテキストだけです。見出しのない `.txt` ファイルは、ゲームのどこへ反映するか判断できないため対象になりません。

## 設定

設定画面（`Ctrl`/`Cmd` + `,`）で `text2frame` を検索すると出てきます。

| 設定 | 既定 | 内容 |
| --- | --- | --- |
| `text2frame.strategy` | `merge` | ゲームへの反映のしかた。通常は既定のままで大丈夫です |
| `text2frame.reviewBeforeApply` | `true` | ボタンで反映・取り出しをするとき、変わる箇所を差分で確認してから書き込む |
| `text2frame.englishTag` | `true` | 取り出すときに英語タグを使う。`false` なら日本語タグを使う |
| `text2frame.omitDefaultTags` | `true` | 取り出すとき、既定と同じ顔・背景・位置のタグを書かない |
| `text2frame.messageCheck` | `auto` | メッセージがウィンドウの幅からはみ出す行を調べるか。`auto` は自動で改行するプラグインが有効なら調べない |
| `text2frame.messageLineLength` | `0` | 顔のないメッセージの1行に入る文字数。`0` ならゲームデータから自動で決める |
| `text2frame.history.keep` | `100` | 反映・取り出しの前の中身を何回ぶん控えるか。`0` なら控えない |
| `text2frame.tryEvent.clearPlayerTransparency` | `true` | 「このページをすぐ実行」で、プレイヤーの透明化を解除してから始める |
| `text2frame.openRunningText` | `false` | テストプレイ中、実行しているイベントのテキストを自動で開く |
| `text2frame.showDatabaseNames` | `true` | スイッチ・変数・マップなどの番号の横に、データベースの名前を薄く表示する |
| `text2frame.usageContextLines` | `2` | 「使っている箇所」の一覧に前後何行ずつ表示するか |
| `text2frame.testPlayPage` | （空） | テストプレイで開くページ。空なら `index.html` |
| `text2frame.textBaseDir` | `text` | テキストの置き場所 |
| `text2frame.dataDir` | `data` | `Map###.json` / `CommonEvents.json` の置き場所 |
| `text2frame.modulePath` | （空） | `Text2Frame.js` のパスを明示指定。通常は不要 |

## ツクールを開いたまま使うときの注意

ツクールはプロジェクト保存時に `data/*.json` を丸ごと書き戻します。
VS Code から反映した内容も、ツクール側で「プロジェクトの保存」をすると失われます。

反映のあとはツクールを**セーブせずに開き直して**ください。

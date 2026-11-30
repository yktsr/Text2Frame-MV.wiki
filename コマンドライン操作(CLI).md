# コマンドライン操作(CLI)

**日本語 | [English](Command-Line-Interface-en)**

プラグインコマンドやVisual Studio Code のプラグイン以外にも、npmパッケージによるコマンドライン操作も提供しています。これにより、より自由度高くText2FrameおよびFrame2Textをお使いいただけます。

## インストール方法/基本的な使い方
Text2FrameとFrame2Textをコマンドライン操作で使うためには、Node.js と npm をインストールしておく必要があります。
これらの使い方についてよくわからない方は、生成AIサービス(ChatGPT等)や検索サイトで調べてください。

Node.jsとnpmがインストールされていれば、**ゲームプロジェクトの最上位フォルダで**、以下のコマンドを実行することでインストールできます。

```bash
npm install -D @yktsr/text2frame-mv
```

別の方法として、GitHub から直接インストールすることもできます。

```bash
npm install -D github:yktsr/Text2Frame-MV
```

どちらの方法でインストールした場合も、以降の `npx` コマンドを実行できます。
インストールが終わると、以下の3つのコマンドが使えるようになります。

-  `npx text2frame`: テキスト → ゲームへの反映
-  `npx frame2text`: ゲーム → テキストへの取り出し
-  `npx t2f-sync`: 双方向の同期

以降のコマンドは、特に断りがない限りゲームプロジェクトの最上位フォルダ（`data` フォルダがある場所）で実行します。`npx` は、このプロジェクトにインストールしたパッケージのコマンドを実行します。

CLIでは、プラグインコマンド版の主な操作を実行できます。以降の節で具体例を説明します。なお、詳細なオプションについてはそれぞれの npx コマンドに `--help` オプションをつけて実行することで閲覧できます。

**⚠️ 注意**: CLIは `data/*.json` を直接書き換えます。ツクールを開いたまま反映・同期した場合、あとでツクール側から「プロジェクトの保存」をすると、CLIで反映した内容が失われることがあります。CLIでゲームへ反映したあとは、ツクールを**セーブせずに開き直して**ください。

## `npx text2frame` の具体的な実行例
以下に、`npx text2frame` におけるCLIの具体的な実行例を示します。

`npx text2frame` は、テキストをゲームのイベントデータへ反映するコマンドです。最初に `--mode` で処理の種類を指定します。

- マップイベントを1つだけ反映するときは `--mode map` を指定します。読み込むテキストは `--text-file`、書き込み先のマップJSONは `--output_path`、対象のイベントとページは `--event_id` と `--page_id` で指定します。
- コモンイベントを1つだけ反映するときは `--mode common` を指定します。`--text-file` と `--output_path` に加えて、対象のコモンイベントを `--common_event_id` で指定します。
- 見出し情報付きテキストをまとめて反映するときは `--mode batch` を指定します。対象フォルダは `--text-dir` で指定します。各テキストの見出しが取り込み先を決めるため、イベントIDなどをコマンドへ個別に書く必要はありません。

`--strategy` には `merge`（統合）または `overwrite`（上書き）を指定できます。省略した場合は `merge` です。単体処理で末尾に追記(add)したい場合だけは、互換用の `--overwrite add` を指定します。一括処理ではaddは指定できません。

### 取り込みの単体処理
テキスト1つからイベント1つを取り込むための具体例を以下に示します。マップIDが1の場合、対象のマップJSONは `data/Map001.json` です。このパスを `--output_path` に指定します。

例1: text/message.txtをマップIDが1, イベントIDが2, ページIDが3へ統合モードで取り込む
```bash
npx text2frame --mode map --text-file text/message.txt --output_path data/Map001.json --event_id 2 --page_id 3 --strategy merge
```
例2: text/message.txtをIDが3のコモンイベントに上書きして取り込む。
```bash
npx text2frame --mode common --text-file text/message.txt --output_path data/CommonEvents.json --common_event_id 3 --strategy overwrite
```

### 取り込みのバッチ処理
指定したフォルダ内にある、見出し情報付きのテキストを一括で取り込む場合の具体例を以下に示します。

例3: textフォルダから統合モードで取り込み、テキストにも反映する。
```bash
npx text2frame --mode batch --text-dir text --strategy merge
```

例4: textフォルダから上書きモードで取り込む
```bash
npx text2frame --mode batch --text-dir text --strategy overwrite
```

## `npx frame2text` の具体的な実行例
以下に、`npx frame2text` におけるCLIの具体的な実行例を示します。

`npx frame2text` は、ゲームのイベントデータをテキストへ取り出すコマンドです。最初に `--mode` で処理の種類を指定します。

- マップイベントを1つだけ取り出すときは `--mode map` を指定します。読み込むマップJSONは `--input_path`、出力するテキストは `--output_path`、対象のイベントとページは `--event_id` と `--page_id` で指定します。`--page_id` を省略した場合は1ページ目です。
- コモンイベントを1つだけ取り出すときは `--mode common` を指定します。`--input_path` に `data/CommonEvents.json`、`--output_path` に出力先テキストを指定し、対象は `--common_event_id` で指定します。
- すべてのイベントをまとめて取り出すときは `--mode batch` を指定します。ゲームデータのフォルダを `--data-dir`、テキストの出力先フォルダを `--text-dir` で指定します。省略した場合はそれぞれ `data` と `text` です。

`--strategy` には `merge`（統合）または `overwrite`（上書き）を指定できます。省略した場合は `merge` です。

### 取り出しの単体処理
イベント1つをテキスト1つに取り出すための具体例を以下に示します。

例5: マップIDが1, イベントIDが2, ページIDが3をtext/message.txtに統合モードで取り出す。
```bash
npx frame2text --mode map --input_path data/Map001.json --output_path text/message.txt --event_id 2 --page_id 3 --strategy merge
```

例6: IDが3のコモンイベントをtext/message.txtに上書きモードで取り出す。
```bash
npx frame2text --mode common --input_path data/CommonEvents.json --output_path text/message.txt --common_event_id 3 --strategy overwrite
```

### 取り出しのバッチ処理
ゲーム中にあるすべてのイベントを指定したフォルダに取り出すための具体例を以下に示します。

例7: textフォルダに統合モードで会話があるイベントだけ取り出す。（dataフォルダを `--data-dir`オプションで指定します。）
```bash
npx frame2text --mode batch --data-dir data --text-dir text --strategy merge --scope conversation
```

例8: textフォルダに上書きモードで見出し情報付きテキストがあるイベントだけ取り出す。（dataフォルダを `--data-dir`オプションで指定します。）
```bash
npx frame2text --mode batch --data-dir data --text-dir text --strategy overwrite --scope custom
```

## `t2f-sync`の具体的な実行例

テキストとイベントの変更を継続的に監視し、両方向に同期するモード（双方向シームレス同期）の開始方法の具体例を以下に示します。継続同期には `start` サブコマンドを指定します。同期を終了したいときは、実行中のターミナルで `Ctrl+C` を押してください。

`npx t2f-sync` は、テキストとゲームの両方をまとめて扱う同期用コマンドです。`start` は最初に1回同期したあと監視を続け、`once` は指定した方向へ1回だけ同期して終了します。

- `--direction` は同期する向きを指定します。`both` は双方向、`push` はテキストからゲームへの反映だけ、`pull` はゲームからテキストへの取り出しだけです。省略した場合は `both` です。
- `--text-dir` は同期するテキストフォルダ、`--data-dir` はゲームデータのフォルダを指定します。省略した場合はそれぞれ `text` と `data` です。
- `--strategy` は `merge`（統合）または `overwrite`（上書き）を指定します。省略した場合は `merge` です。

例9: textフォルダ内のテキストを監視し、テキストかイベントが修正されると統合モードで両者に反映される
```bash
npx t2f-sync start --direction both --text-dir text --strategy merge
```

例10: textフォルダ内のテキストを監視し、テキストが修正されると、上書きモードでイベントに書き込まれる
```bash
npx t2f-sync start --direction push --text-dir text --strategy overwrite
```

## ツクール版のプラグインパラメータにあった会話ウィンドウの設定

`text2frame`、`frame2text`、`t2f-sync` のいずれも、会話ウィンドウの背景と表示位置のデフォルト値を指定できます。これらは、ツクール版ではText2Frame.jsのプラグインパラメータとして設定できるものです。

| オプション | 指定できる値 | デフォルト |
| --- | --- | --- |
| `--background` | `Window`（ウインドウ）、`Dim`（暗くする）、`Transparent`（透明） | `js/plugins/Text2Frame.js`があるならその設定（プラグインパラメータ）を参照する。ないなら`Window` |
| `--window-position` | `Top`（上）、`Middle`（中）、`Bottom`（下） | `js/plugins/Text2Frame.js`があるならその設定（プラグインパラメータ）を参照する。ないなら`Bottom` |

3コマンドとも、明示したオプションが最優先です。省略した項目は、対象プロジェクトの `js/plugins.js` にあるText2Frameのプラグインパラメータから読みます。読み取れない場合は上記のデフォルトを使います。ゲームの設定を読むには、Text2Frameがプラグイン管理で有効になっており、`js/plugins/Text2Frame.js` が存在し、背景・位置・コメントアウト記号の3つの設定が揃っている必要があります。プロジェクトルートは通常カレントディレクトリですが、`--root` でも指定できます。

例えば、背景を透明、位置を上として取り出し、同じ設定でゲームに戻す場合は次のようにします。

```bash
npx frame2text --mode batch --background Transparent --window-position Top
npx text2frame --mode batch --background Transparent --window-position Top
```

`t2f-sync` では同じオプションが取り出しと反映の両方に使われます。

```bash
npx t2f-sync start --background Transparent --window-position Top
```

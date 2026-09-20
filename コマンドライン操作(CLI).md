# コマンドライン操作(CLI)

**日本語**（このページは日本語のみです / Japanese only）

ターミナルからまとめて処理したい人向けのページです。
ボタン操作だけで反映・取り出しをしたい方は [Visual Studio Code 拡張](VisualStudioCode拡張)をお使いください。

CLI・プラグインコマンド・VS Code 拡張は**同じ `.t2f-base`** を使うので、混ぜて使えます。

## 導入

npm パッケージとして導入します。**ゲームへのプラグイン導入とは別チャネル**です
（npm パッケージはプラグインファイルではありません）。

```bash
npm install -D @yktsr/text2frame-mv
```

これで3つのコマンドが使えるようになります。

| コマンド | 内容 |
| --- | --- |
| `npx frame2text` | 取り出し（ゲーム → テキスト） |
| `npx text2frame` | 反映（テキスト → ゲーム） |
| `npx t2f-sync` | 双方向の同期 |

GitHub から直接入れることもできます（`npm install -D github:yktsr/Text2Frame-MV`）。
この場合も同じく `npx frame2text ...`、`npx text2frame ...`、`npx t2f-sync ...` で呼び出せます。

## 一括取り出し（ゲーム → テキスト）

`data/` を走査して、`text/` 以下に[見出し](テキストファイルの書き方#見出しについてversion-230以降)付きで書き出します。
出力先は `text/map001_event001_page1.txt` のように、イベントごとのファイル名で決まります。

```bash
npx frame2text --mode batch --data-dir data --text-dir text
```

既定は**統合(merge)**なので、テキストに書いた内容は残ります。
白紙から取り直したいときだけ `--strategy overwrite` を付けます。

```bash
npx frame2text --mode batch --data-dir data --text-dir text --strategy overwrite
```

## 一括反映（テキスト → ゲーム）

`text/` 以下の見出し付き `.txt` を再帰的に走査して反映します。
どのイベントに反映するかは、各ファイルの見出しだけで決まります。

```bash
npx text2frame --mode batch --text-dir text
```

こちらも既定は**統合(merge)**です。

- 先頭に見出し（front matter）を持たない `.txt` はスキップされます。
- 複数の言語版・版違いを並行して扱う場合は、`--text-dir text-ja` と `--text-dir text-en` のように、テキストの置き場所自体を分けてください。`--locale` オプションはありません。
- `--watch` を付けると `text` ディレクトリを監視し、見出しを持つ `.txt` の保存時に自動で反映します。

## 双方向同期（t2f-sync）

反映と取り出しを1コマンドで面倒みるコントローラです。

```bash
# 一度だけ同期（取り出し → 反映）
npx t2f-sync --direction both

# 監視して自動同期
npx t2f-sync --watch --direction both
```

| オプション | 既定 | 内容 |
| --- | --- | --- |
| `--direction <both\|push\|pull>` | `both` | 同期の方向 |
| `-t, --text-dir <dir>` | `text` | テキストの置き場所 |
| `-d, --data-dir <dir>` | `data` | ゲームデータの置き場所 |
| `--root <dir>` | 実行時のカレントディレクトリ | プロジェクトの場所。`data/`、`text/`、`.t2f-base` の基準 |
| `-s, --strategy <merge\|overwrite>` | `merge` | 反映・取り出しのやり方 |
| `--watch` | - | 監視モード |
| `--debounce <ms>` | `250` | 監視時に変更をまとめる待ち時間 |
| `--poll` | - | ネットワーク・WSL 上で監視をポーリング方式にする |

自分が書いたファイルは内容のハッシュで覚えているので、テキスト → ゲーム → テキストの無限ループにはなりません。

## ファイル単位の指定（1件だけ処理したいとき）

```bash
# 1つのイベントを取り出す
npx frame2text --mode map --input_path data/Map001.json \
  --output_path text/map001_event001_page1.txt --event_id 1 --page_id 1

# 1つのイベントへ反映する
npx text2frame --mode map --text_path text/map001_event001_page1.txt \
  --output_path data/Map001.json --event_id 1 --page_id 1
```

## 衝突したとき

同じ場所をテキストとゲームの両方で変えると衝突し、目印3行つきで両方が残ります。
解消の手順は[変更の統合と衝突の解消](変更の統合と衝突の解消)を参照してください。

CLI では、衝突したファイル名が警告として表示されます。

## ツクールを開いたまま使うときの注意

ツクールはプロジェクト保存時に `data/*.json` を丸ごと書き戻すため、
反映済みの内容が保存操作で失われることがあります。
反映のあとはツクールを**セーブせずに開き直して**ください。

## もっと詳しく

すべてのオプションやライブラリとしての使い方は、リポジトリの
[README](https://github.com/yktsr/Text2Frame-MV#フォルダ一括同期と英語化ワークフローcli)を参照してください。

## 関連ページ

- [テキストとゲームの双方向ワークフロー](テキストとゲームの双方向ワークフロー)
- [変更の統合と衝突の解消](変更の統合と衝突の解消)
- [Visual Studio Code 拡張](VisualStudioCode拡張)

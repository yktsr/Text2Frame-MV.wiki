# Command-Line Interface (CLI)

**[日本語](コマンドライン操作(CLI)) | English**

In addition to plugin commands and the Visual Studio Code extension, Text2Frame and Frame2Text can be used from the command line through an npm package.

## Installation and basic usage

Install Node.js and npm first. Then, from the **root of your game project**, run:

```bash
npm install -D @yktsr/text2frame-mv
```

You can alternatively install directly from GitHub:

```bash
npm install -D github:yktsr/Text2Frame-MV
```

This makes the following commands available:

- `npx text2frame`: apply text to the game
- `npx frame2text`: export game data to text
- `npx t2f-sync`: synchronize in both directions

Unless noted otherwise, run the commands below from the project root (the directory containing `data`). `npx` runs the version installed in this project. Use `--help` with any command to see every available option.

**Warning:** The CLI edits `data/*.json` directly. If RPG Maker is open and you later save the project there, its save can discard CLI changes. After applying changes through the CLI, **close and reopen RPG Maker without saving**.

## `npx text2frame` examples

`npx text2frame` applies text to event data. Choose a processing type with `--mode`:

- `map`: apply one text file to one map event. Specify `--text-file`, `--output_path`, `--event_id`, and `--page_id`.
- `common`: apply one text file to one common event. In addition to `--text-file` and `--output_path`, specify `--common_event_id`.
- `batch`: apply every text file with header information. Specify its directory with `--text-dir`; each header determines its destination.

Set `--strategy` to `merge` or `overwrite`; the default is `merge`. For a single-file operation only, use the legacy-compatible `--overwrite add` to append at the end. Batch processing cannot use `add`.

### Apply one file

For map ID 1, the map JSON file is `data/Map001.json`.

Example 1: apply `text/message.txt` to map 1, event 2, page 3 using merge mode.

```bash
npx text2frame --mode map --text-file text/message.txt --output_path data/Map001.json --event_id 2 --page_id 3 --strategy merge
```

Example 2: overwrite common event 3 with `text/message.txt`.

```bash
npx text2frame --mode common --text-file text/message.txt --output_path data/CommonEvents.json --common_event_id 3 --strategy overwrite
```

### Batch apply

Example 3: apply text in the `text` directory in merge mode and update the text as well.

```bash
npx text2frame --mode batch --text-dir text --strategy merge
```

Example 4: apply the `text` directory in overwrite mode.

```bash
npx text2frame --mode batch --text-dir text --strategy overwrite
```

## `npx frame2text` examples

`npx frame2text` exports game event data to text. Choose a processing type with `--mode`:

- `map`: export one map event. Specify `--input_path`, `--output_path`, `--event_id`, and `--page_id`. Omitting `--page_id` selects page 1.
- `common`: export one common event. Use `data/CommonEvents.json` for `--input_path`, provide an output file with `--output_path`, and select it with `--common_event_id`.
- `batch`: export every event. `--data-dir` selects game data and `--text-dir` selects the output directory; they default to `data` and `text`.

Set `--strategy` to `merge` or `overwrite`; the default is `merge`.

### Export one file

Example 5: export map 1, event 2, page 3 to `text/message.txt` using merge mode.

```bash
npx frame2text --mode map --input_path data/Map001.json --output_path text/message.txt --event_id 2 --page_id 3 --strategy merge
```

Example 6: overwrite `text/message.txt` with common event 3.

```bash
npx frame2text --mode common --input_path data/CommonEvents.json --output_path text/message.txt --common_event_id 3 --strategy overwrite
```

### Batch export

Example 7: export only events containing conversation to `text` in merge mode.

```bash
npx frame2text --mode batch --data-dir data --text-dir text --strategy merge --scope conversation
```

Example 8: export only events that already have header-bearing text files to `text` in overwrite mode.

```bash
npx frame2text --mode batch --data-dir data --text-dir text --strategy overwrite --scope custom
```

## `npx t2f-sync` examples

This mode continually watches text and event changes and synchronizes in both directions. Use the `start` subcommand to keep it running; press `Ctrl+C` in the active terminal to stop it. Use `once` to synchronize in the selected direction once and exit.

- `--direction`: `both` for both directions, `push` for text to game only, or `pull` for game to text only. The default is `both`.
- `--text-dir` and `--data-dir`: text and game-data directories, defaulting to `text` and `data`.
- `--strategy`: `merge` or `overwrite`, defaulting to `merge`.

Example 9: watch `text` and merge changes in either text or events in both directions.

```bash
npx t2f-sync start --direction both --text-dir text --strategy merge
```

Example 10: watch `text` and overwrite game events whenever text changes.

```bash
npx t2f-sync start --direction push --text-dir text --strategy overwrite
```

## Message window settings from the RPG Maker plugin

`text2frame`, `frame2text`, and `t2f-sync` can all specify defaults for message window backgrounds and positions. In RPG Maker, these are configured as plugin parameters for Text2Frame.js.

| Option | Values | Default |
| --- | --- | --- |
| `--background` | `Window`, `Dim`, `Transparent` | The plugin parameter when `js/plugins/Text2Frame.js` is installed; otherwise `Window` |
| `--window-position` | `Top`, `Middle`, `Bottom` | The plugin parameter when `js/plugins/Text2Frame.js` is installed; otherwise `Bottom` |

For all three commands, explicitly specified options take precedence. Omitted options are read from the Text2Frame plugin parameters in the project's `js/plugins.js`; if they cannot be read, the defaults above are used. To read the game settings, Text2Frame must be enabled in the plugin manager, `js/plugins/Text2Frame.js` must exist, and all three settings for background, position, and comment character must be present. The project root is normally the current directory; use `--root` to specify another one.

For example, export with transparent backgrounds and top positions as defaults, then apply with the same settings:

```bash
npx frame2text --mode batch --background Transparent --window-position Top
npx text2frame --mode batch --background Transparent --window-position Top
```

With `t2f-sync`, the same options apply when both exporting and applying:

```bash
npx t2f-sync start --background Transparent --window-position Top
```

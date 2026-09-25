# Seamless Bidirectional Synchronization

**[日本語](双方向シームレス同期) | English**

The preceding features run a plugin command, apply events to RPG Maker, and finish. This feature instead continuously watches text and RPG Maker event data (the JSON files in `data`) and synchronizes changes immediately in both directions.

`push`, which syncs text to the game only, does not require Frame2Text. `both` and `pull`, which respectively sync in both directions and from game to text only, require Frame2Text.

Once started, edits to text during test play or event testing are automatically converted and applied to RPG Maker. Conversely, after you edit an event and save the project, the text is updated immediately.

As with [Batch Import from a Folder](Batch-Import-from-Folder-en), only text files with header information are processed. Files without headers are ignored.

## Recommended preparation

As with batch import, we recommend using Frame2Text to export the events you want to edit as text before starting synchronization. You may delete any exported files you do not want to edit.

## Starting in RPG Maker MZ

Create the **Start Text and Game Synchronization** plugin command. The default settings are normally appropriate. Run it during test play or an event test.

## Starting in RPG Maker MV

Create either of the following plugin commands and run it during test play or an event test:

```
START_DATA_SYNC
```

```
テキストとゲームの同期を開始
```

Arguments control its behavior. **Unlike other plugin commands, seamless bidirectional synchronization does not use plugin parameters.**

- First argument: synchronization direction
  - `both`: both directions (default)
  - `push`: text to game only
  - `pull`: game to text only
- Second argument: text directory (default: `text`)
- Third argument: strategy
  - `merge`: merge (default)
  - `overwrite`: overwrite

Example 1: watch the `text` directory and merge any text or event changes in both directions. This is the same as providing no arguments.

```
START_DATA_SYNC both text merge
```

```
テキストとゲームの同期を開始 双方向 text 統合
```

Example 2: watch the `text` directory and overwrite game events whenever text changes.

```
START_DATA_SYNC push text overwrite
```

```
テキストとゲームの同期を開始 テキスト→ゲームだけ text 上書き
```

## Behavior after synchronization starts

The text files with headers in the target directory (default: `text`) and game event JSON files in `data` are watched. Editing a text file applies it to the RPG Maker event; editing an event and saving the project applies it to text, whenever the selected direction includes that operation.

## Caution during synchronization

Creating a new text file with header information while synchronization is running overwrites its destination event with the file's contents. Prepare all necessary text files before starting whenever possible.

## Stopping synchronization

Close test play or the event test, or run either of the following plugin commands:

```
STOP_DATA_SYNC
```

```
テキストとゲームの同期を停止
```

## Other notes

- Progress is printed to the console (`F8`), not the game screen.
- The default strategy is `merge`, unlike batch import's default `add`. Appending is not available here because repeated synchronization would accumulate duplicate content.

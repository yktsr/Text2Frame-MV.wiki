# Batch Import from a Folder

**[日本語](フォルダから一括取り込み) | English**

The imports described so far target one text file. Batch import lets you select a folder and import all of its text files at once.

The destination of each file is read from its header information. To use batch import, write the map ID, event ID, and page ID—or a common event ID—in that header. See [Specifying the Import Destination in Text](Specifying-Import-Destinations-en) for its format.

Files without header information are ignored.

## RPG Maker MZ

Choose the **Batch Import from Folder** plugin command and set its arguments as shown in the dialog.

## RPG Maker MV

Create one of the following plugin commands and run it during test play or an event test:

```
BATCH_IMPORT_MESSAGES_FROM_FOLDER
```

```
フォルダから一括取り込み
```

The target folder and strategy default to the same plugin parameters as a single-file import. You can override them with arguments.

Example 1: import from `text` using merge mode.

```
BATCH_IMPORT_MESSAGES_FROM_FOLDER text merge
```

```
フォルダから一括取り込み text 統合
```

Example 2: import from `text` by appending at the end.

```
BATCH_IMPORT_MESSAGES_FROM_FOLDER text add
```

```
フォルダから一括取り込み text 末尾に追記
```

Example 3: import from `text` using overwrite mode.

```
BATCH_IMPORT_MESSAGES_FROM_FOLDER text overwrite
```

```
フォルダから一括取り込み text 上書き
```

## Note on merge mode

As with single-file processing, merge mode requires Frame2Text.

## Recommended workflow

Frame2Text can export the current RPG Maker events to text according to a consistent naming scheme. By default it exports only events with conversations; set its export scope to `all` to export every event. The output includes headers for the corresponding events and pages.

If you are already making a game, it is usually easier to export the events to text first and then use batch import. See the [Frame2Text documentation](Frame2Text-en) for details.

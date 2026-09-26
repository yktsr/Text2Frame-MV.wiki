# Reverse Conversion Plugin Frame2Text

**[日本語](逆変換プラグインFrame2Text) | English**

We also provide Frame2Text, a plugin that exports RPG Maker MV/MZ event commands to text in the Text2Frame notation format.

This was developed based on a proposal and implementation submitted by:
- inazumasoft:Shick
  - [Inazuma Soft Production Support Department](https://ci-en.net/creator/12715)


## Execution Method for RPG Maker MV
1. Create a folder in the project's top-level folder (where data and img are located).

2. Note down the map ID, event ID, page ID, and common event ID you want to export to a text file.
    - Map ID is listed in the upper left of the window that appears when you right-click a map on the left side of the screen and select "Edit".
    - Event ID is listed in the upper left of the event editor that appears when you double-click an event.
    - Page ID is listed below the event name in the event editor.
    - Common event ID can be checked from the data list of common events in the database.

3. Edit the plugin parameters from the plugin management screen as follows:
    - Enter the folder name you created in step 1 in "Output Folder Name". (Default is text)
    - Enter the desired text file name in "Output File Name". (Default is message.txt)
    - Enter the common event ID you noted in step 2 in "Output Common Event ID". (Default is 1)
    - Enter the map ID you noted in step 2 in "Output Map ID". (Default is 1)
    - Enter the event ID you noted in step 2 in "Output Event ID". (Default is 2)
    - Enter the page ID you noted in step 2 in "Output Page ID". (Default is 1)
    - Enter true or false in "English Tags" for the language to be output to text. (Default is true (English))
        - Example of name tag when true: `<Name: Harold>`
        - Example of name tag when false: `<名前: ハロルド>`

4. Create a plugin command with one of the following:
    - To export a map event, execute one of the following plugin commands:
       - `EXPORT_EVENT_TO_MESSAGE`
       - `イベントをメッセージにエクスポ－ト`
    - To export a common event, execute one of the following plugin commands:
       - `EXPORT_CE_TO_MESSAGE`
       - `コモンイベントをメッセージにエクスポート`

5. Execute the created event command via test play or event test.
    - If successful, messages will be displayed showing the exported MapID, EventID, PageID, Common EventID, folder, and file name.
    - If failed, messages like `Save failed./ 保存に失敗しました ファイルが開いていないか確認してください` will be displayed.
      - In this case, check that the specified folder has been created and that the specified file is not open.

### Plugin Command Arguments for RPG Maker MV
By setting arguments in the plugin command for RPG Maker MV, you can execute with different parameters than those specified in the plugin parameters, such as text files and map IDs.

Example 1: Export map ID 1, event ID 2, page ID 3 to text/message.txt
```
EXPORT_EVENT_TO_MESSAGE text message.txt 1 2 3
```
```
イベントをメッセージにエクスポ－ト text message.txt 1 2 3
```

Example 2: Export common event ID 3 to text/message.txt
```
EXPORT_CE_TO_MESSAGE text message.txt 3
```
```
コモンイベントをメッセージにエクスポート text message.txt 3
```

## Execution Method for RPG Maker MZ
1. Create a folder in the project's top-level folder (where data and img are located).

2. Note down the map ID, event ID, page ID, and common event ID you want to export to a text file.
   - Map ID is listed in the upper left of the window that appears when you right-click a map on the left side of the screen and select "Edit".
   - Event ID is listed in the upper left of the event editor that appears when you double-click an event.
   - Page ID is listed below the event name in the event editor.
   - Common event ID can be checked from the data list of common events in the database.

3. Edit the plugin parameters from the plugin management screen as follows:
   - Enter true or false in "English Tags" for the language to be output to text. (Default is true (English))
        - Example of name tag when true: `<Name: Reid>`
        - Example of name tag when false: `<名前: リード>`

4. Create a plugin command using the following procedure:
    - To export a map event:
      - Select "Export Event".
      - Enter the folder name you created in step 1 in "Output Folder Name". (Default is text)
      - Enter the desired text file name in "Output File Name". (Default is message.txt)
      - Enter the map ID you noted in step 2 in "Output Map ID". (Default is 1)
      - Enter the event ID you noted in step 2 in "Output Event ID". (Default is 2)
      - Enter the page ID you noted in step 2 in "Output Page ID". (Default is 1)
    - To export a common event:
      - Select "Export Common Event".
      - Enter the folder name you created in step 1 in "Output Folder Name". (Default is text)
      - Enter the desired text file name in "Output File Name". (Default is message.txt)
      - Enter the common event ID you noted in step 2 in "Output Common Event ID". (Default is 1)

5. Execute the created event command via test play or event test.
    - If successful, messages will be displayed showing the exported MapID, EventID, PageID, Common EventID, folder, and file name.
    - If failed, messages like `Save failed./ 保存に失敗しました ファイルが開いていないか確認してください` will be displayed.
      - In this case, check that the specified folder has been created and that the specified file is not open.

## Precautions
- The plugin author cannot respond to the restoration of corrupted projects under any circumstances, so please be careful.
- Text file character encoding only supports UTF-8.

## Batch Export to a Folder

The exports described above target a single text file. Frame2Text can also export the events in a game to a specified folder. By default, it exports only events that contain conversations; use **Export Scope** to change the selection.

If no header-bearing text file for an export target exists in the folder, Frame2Text automatically creates one using its naming convention. Regular-event filenames include the map hierarchy, map name, event name, and IDs. Common-event filenames include the common event ID and name.

If a header-bearing text file that identifies the same destination as an export target already exists, Frame2Text uses that existing file as the output destination. With `overwrite`, it replaces the file contents; with `merge`, it merges them with the existing contents. It does not create a new file in this case.

### Export Scope

Batch export provides the following four scopes. In RPG Maker MV, set the default with the **Batch Export Scope** plugin parameter, or override it with a plugin-command argument. In RPG Maker MZ, set it with the plugin-command argument.

- Conversations only / `conversation`

  Exports events that contain at least one of **Show Text**, **Show Choices**, or **Show Scrolling Text**. This is the default.

- Header-bearing text files only / `custom`

  Exports only map events and common events that are described by header-bearing text files in the destination folder. No new text files are created.

- Non-empty events only / `nonempty`

  Exports events that contain at least one command.

- All / `all`

  Exports every event, regardless of its contents.

Even if a header-bearing text file already exists, its event's text file is not updated when that event does not satisfy the selected export scope.

### RPG Maker MZ

Choose the **Batch Export to Folder** plugin command and set its arguments as shown in the dialog.

### RPG Maker MV

Create one of the following plugin commands, then run it during test play or an event test:

```
BATCH_EXPORT_MESSAGES_TO_FOLDER
```

```
フォルダへ一括取り出し
```

The destination folder and export strategy default to the same plugin parameters as a single-file export. You can override them with arguments.

Example 1: Export only events with conversations to the `text` folder using merge mode.

```
BATCH_EXPORT_MESSAGES_TO_FOLDER text merge conversation
```

```
フォルダへ一括取り出し text 統合 会話があるものだけ
```

Example 2: Overwrite only events with existing header-bearing text files in the `text` folder.

```
BATCH_EXPORT_MESSAGES_TO_FOLDER text overwrite custom
```

```
フォルダへ一括取り出し text overwrite 見出し情報付きテキストだけ
```

# Visual Studio Code Extension

**[日本語](VisualStudioCode拡張) | English**

With the **Text2Frame Language Support** extension for [Visual Studio Code](https://code.visualstudio.com), you can import text into your game and export it back with a single button—without creating plugin commands.

- Marketplace: https://marketplace.visualstudio.com/items?itemName=yktsr.text2frame-language-support

![VS Code extension](https://raw.githubusercontent.com/yktsr/Text2Frame-MV/master/vscode.png)

## What it can do

- **Import and export with one button.** You do not need to launch RPG Maker or run a test play.
- **Syntax highlighting and completion.** Tag spelling errors are visible immediately.
- **Import automatically on save.** Save a text file to apply it to the game.
- It uses the same **`.t2f-base`** data as the plugin commands and CLI, so you can use them together.

## Installation

1. Open the Extensions view in Visual Studio Code (`Ctrl`/`Cmd` + `Shift` + `X`).
2. Search for `Text2Frame` and install it.
3. Open your RPG Maker project folder—the one containing `data` and `img`—in VS Code.

`Text2Frame.js` and `Frame2Text.js` are bundled with the extension; no separate setup is required.

## Commands

Run these from the Command Palette (`Ctrl`/`Cmd` + `Shift` + `P`).

| Command | Description |
| --- | --- |
| Apply to Game (This File) | Apply the open text file to the game. |
| Apply to Game (All) | Apply every file below the directory configured by `text2frame.textBaseDir`. |
| Export from Game (This File) | Export the event corresponding to the open text file. |
| Export from Game (All) | Export all events and common events. |
| Re-export All (Overwrite) | Replace all text with the current game contents. |
| Apply to Game on Save | Toggle applying text whenever it is saved. |
| Export Conversations Only | Export only Show Text commands. |
| Show Compilation Result | Inspect the event commands generated from the text. |

The default strategy for Apply to Game and Export from Game is **merge**.

Apply to Game (This File), Apply to Game on Save, and Apply to Game (All) only process text files that begin with a header: the destination information enclosed by `---`. A `.txt` file without a header is skipped because its destination cannot be determined.

## Settings

Open Settings (`Ctrl`/`Cmd` + `,`) and search for `text2frame`.

| Setting | Default | Description |
| --- | --- | --- |
| `text2frame.strategy` | `merge` | How changes are applied to the game. The default is normally appropriate. |
| `text2frame.reviewBeforeApply` | `true` | Show a diff before writing changes made by a button action. |
| `text2frame.englishTag` | `true` | Use English tags when exporting. Set to `false` for Japanese tags. |
| `text2frame.omitDefaultTags` | `true` | Omit face, background, and position tags that equal their defaults when exporting. |
| `text2frame.messageCheck` | `auto` | Check for message lines wider than the window. `auto` skips this when an automatic line-wrap plugin is enabled. |
| `text2frame.messageLineLength` | `0` | Characters per line for a message without a face. `0` detects it from game data. |
| `text2frame.history.keep` | `100` | Number of pre-import/export versions to retain. `0` retains none. |
| `text2frame.tryEvent.clearPlayerTransparency` | `true` | When running this page immediately, make the player visible first. |
| `text2frame.openRunningText` | `false` | Open the text for the currently running event during test play. |
| `text2frame.showDatabaseNames` | `true` | Display database names faintly next to switch, variable, map, and similar IDs. |
| `text2frame.usageContextLines` | `2` | Number of surrounding lines shown for each usage location. |
| `text2frame.testPlayPage` | (empty) | Page to open for test play; empty uses `index.html`. |
| `text2frame.textBaseDir` | `text` | Directory containing text files. |
| `text2frame.dataDir` | `data` | Directory containing `Map###.json` and `CommonEvents.json`. |
| `text2frame.modulePath` | (empty) | Explicit path to `Text2Frame.js`; normally unnecessary. |

## When RPG Maker is open

RPG Maker rewrites all `data/*.json` files when the project is saved. If you save the project in RPG Maker after applying changes from VS Code, those changes will be lost.

After applying changes, **close and reopen RPG Maker without saving the project**.

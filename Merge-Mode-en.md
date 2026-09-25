# Apply Strategy: Merge Mode

**[日本語](反映方法の統合・mergeモードについて) | English**

Added in version 2.3.0, merge mode applies text to RPG Maker events while preserving edits made on both sides. It also writes RPG Maker-side event edits back to the text.

Merge mode requires Frame2Text, so install that plugin as well.

**On its first run only, merge mode effectively behaves as overwrite mode.** The event's contents are replaced with the text, so use it carefully. From the second run onward, it detects conflicts between edits on both sides.

For example, suppose this text has been imported into RPG Maker:

```
<Name: Harold>
Hello.
It's a nice day today!

<Name: Reid>
It is!
```

You add a line for Reid in the text:

```
<Name: Harold>
Hello.
It's a nice day today!

<Name: Reid>
It is!

<Name: Reid>
By the way…
```

Before importing the text, you change the first message's speaker from Harold to Therese in RPG Maker:

```
<Name: Therese>
Hello.
It's a nice day today!

<Name: Reid>
It is!
```

When you import in merge mode, both changes are preserved, and the text is updated to match the latest event state. Frame2Text is required for that write-back.

```
<Name: Therese>
Hello.
It's a nice day today!

<Name: Reid>
It is!

<Name: Reid>
By the way…
```

## When text and event edits conflict

Merge mode can incorporate independent changes from text and events. It cannot decide which version is correct when both sides change the same message differently. In that case it shows an alert and writes both versions to the text, like this:

```
<comment>
=== Text change / from text ===
</comment>
(text-side content)
<comment>
=== RPG Maker change / from game ===
</comment>
(game-side content)
<comment>
=== Keep one, then delete these three marker lines ===
</comment>
```

Keep the correct version, remove the other version and the marker lines, then run the plugin command again. The text between `<comment>` and `</comment>` is used to mark the conflict sections created by Text2Frame.

## The `.t2f-base` merge-state directory

The first merge import creates a `.t2f-base` directory in the project root. It stores information used to detect conflicts and normally does not need to be edited.

## Resetting merge-state information

If a conflict occurs, or repeated unintended edits make recovery impractical, delete the entire `.t2f-base` directory. Then run a Text2Frame or Frame2Text command in merge mode. With Text2Frame the text becomes the source of truth; with Frame2Text the event becomes the source of truth.

Because it is a hidden directory, you may need to configure your file manager to show hidden files.

## Text layout after a merge

After merge mode updates the text, message and tag positions may shift. This does not change game behavior and does not delete what you wrote.

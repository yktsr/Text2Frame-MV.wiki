# Apply Strategy Options

**[日本語](反映方法のオプション) | English**

Text imports have three strategies. In RPG Maker MV, choose one with the **Apply Strategy** plugin parameter; in RPG Maker MZ, choose it with the corresponding plugin-command argument. **Merge** is recommended.

- **Append (`add`):** append the content to the end of the event. This is the default.
- **Merge (`merge`):** preserve edits made in RPG Maker while applying the text, then update the text with the same result. An alert is shown if changes conflict. **Requires the Frame2Text reverse-conversion plugin.** The first run effectively overwrites the target, so use it carefully. See [Merge Mode](Merge-Mode-en) for details.
- **Overwrite (`overwrite`):** delete the target event's contents and write the new contents. This is irreversible; use it carefully.

For compatibility with settings from versions before 2.3.0, these two values can also be selected, but may be removed in a future update. Migrate to the equivalent strategy above if you use either one.

- **Overwrite (= `overwrite`):** the same as Overwrite.
- **Do not overwrite (= `add`):** the same as Append.

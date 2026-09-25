# Specifying the Import Destination in Text

**[日本語](テキスト内に取り込み先を記述する) | English**

Besides plugin-command arguments and plugin parameters, an import destination can be written directly in a text file.

Put header information such as the following at the top of the text.

Example 1: import into map ID 1, event ID 2, page ID 3.

```
---
kind: event
mapId: 1
eventId: 2
pageId: 3
---
(text content follows)
```

Example 2: import into common event ID 1.

```
---
kind: common
commonEventId: 1
---
(text content follows)
```

The header must start and end with `---` (three hyphens).

Features in Frame2Text and elsewhere may automatically add other keys and values, such as `generator`, to the header. These may be needed internally, so please avoid removing them where possible.

For text with this header, the destination in the header takes priority. The precedence order is:

1. Header information at the top of the text
2. Plugin-command arguments
3. Plugin parameters

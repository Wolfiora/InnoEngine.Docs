---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3cbd516a66244beaa087aec45f5e64ef2ec5cbd1e143a7989d5cb875d661004d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.SaveLayoutIfChanged
title: EditorContext.SaveLayoutIfChanged
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 9956e3bd3e57b7ff7ef11c1bc4cae8f43e6142ef07199b1d6c0ab07a818dd011
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

`true` when a changed document was written.

## Exceptions

**Exception `T:System.IO.IOException`:** Thrown when the layout document cannot be written atomically.

**Exception `T:System.UnauthorizedAccessException`:** Thrown when the layout document is inaccessible.

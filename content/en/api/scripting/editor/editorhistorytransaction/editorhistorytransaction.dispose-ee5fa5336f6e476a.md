---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ee5fa5336f6e476a0900a99e07e95473b62064cedfcad23f292e9f4e9494f347
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorHistoryTransaction.Dispose
title: EditorHistoryTransaction.Dispose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 0521701c32058e17019596ce34171fccaaa260639b209638ec1bea8f01c3c8b1
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Rollback failed. A state-preserving failure retains this transaction for an explicit retry; a compensation failure faults History. Neither failure implicitly commits edits.

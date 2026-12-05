---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7969430eadf57e9c38538213125d41fec2de3c2d34e3b7637f59337027d453c1
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorHistoryTransaction.Dispose
title: EditorHistoryTransaction.Dispose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 11606dd03dcbe17f31e9134be6069e349f656e631ae8c1ce57856f41534b2749
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Rollback failed. A state-preserving failure retains this transaction for an explicit retry; a compensation failure faults History. Neither failure implicitly commits edits.

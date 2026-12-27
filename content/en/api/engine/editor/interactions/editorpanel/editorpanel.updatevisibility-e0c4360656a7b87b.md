---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e0c4360656a7b87bbbeaab61e56842e5e114b079247a5aac7a8bbaa0d5dd8cbf
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.UpdateVisibility(Inno.Editor.Interactions.EditorContext)
title: EditorPanel.UpdateVisibility
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: dcab97aac3ed2035381edea327b9375bf87b76043fc98ac99da5b8cbc08dddfd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The borrowed context whose services remain available during callbacks.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The context is null.

**Exception `T:System.InvalidOperationException`:** The panel has not completed attachment.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** Closing work has not drained; retain the panel and retry.

## Remarks

Opening and refresh failures schedule close compensation. Non-pending callback failures propagate to the extension owner.

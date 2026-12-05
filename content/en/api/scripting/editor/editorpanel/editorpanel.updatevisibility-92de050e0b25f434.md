---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.92de050e0b25f4346a96086b1cecdad8c2b8862a384099167b358d209e1bcf4f
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorPanel.UpdateVisibility(InnoEditor.Core.EditorContext)
title: EditorPanel.UpdateVisibility
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 6eb6c388764e5cc6f376682a4bbde8df29036df64af9340d00c4f525b6f96cf8
apiScope: Editor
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

Opening failures schedule close compensation. Non-pending callback failures propagate to the extension owner.

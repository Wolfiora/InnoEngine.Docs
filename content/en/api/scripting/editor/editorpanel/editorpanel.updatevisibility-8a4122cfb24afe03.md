---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8a4122cfb24afe03ff37eb879adea5954525baef405d4df030889172d9d17e93
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.UpdateVisibility(InnoEditor.Interactions.EditorContext)
title: EditorPanel.UpdateVisibility
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 30566ffbc56b286624c4856c5b513b87c7cdcc5b5ea8d57e300e2503fec18e95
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

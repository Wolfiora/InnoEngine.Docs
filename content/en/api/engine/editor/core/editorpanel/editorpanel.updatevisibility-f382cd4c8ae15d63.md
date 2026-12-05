---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f382cd4c8ae15d6309dcf40c43345ab9ea268c6b1c8e8841654e34b52c5c98ea
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorPanel.UpdateVisibility(Inno.Editor.Core.EditorContext)
title: EditorPanel.UpdateVisibility
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: d33b2c80d3c37fe115147ee2e07d4cf39eb7f5e39f76e1ec7daf3839f97a3e29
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

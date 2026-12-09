---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.921e91d99ea1393e2fcc6caf99523444013063378b6130dcdf41432f40e1252c
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.Detach(Inno.Editor.Interactions.EditorContext)
title: EditorPanel.Detach
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 370c11fa96c204528c58252c17a1eae4e52b9ee6bfb509c60ba4094218205d7b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being detached.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** Panel work is still active. The owner must retain the panel and its dependencies and retry detachment.

## Remarks

Also compensates partial attachment. Completed detachment is idempotent; a pending panel cannot draw.

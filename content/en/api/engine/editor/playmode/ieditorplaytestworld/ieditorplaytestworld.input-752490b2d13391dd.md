---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.752490b2d13391ddb8c330e2b74a03b33b9206c9a2bffea3b15e8576dbd22a79
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.IEditorPlayTestWorld.Input(Inno.Editor.PlayMode.EditorRuntimeInput)
title: IEditorPlayTestWorld.Input
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 86a4ef1cebe4cf3c93573ff2eef974a60cc701e1752d297d5459c4e08350e596
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `input`:** The event or focus operation to apply. Use `P:Inno.Editor.PlayMode.IEditorPlayTestWorld.outputGeneration` and explicitly acquire focus before delivering ordinary device events.

## Exceptions

**Exception `T:System.ArgumentNullException`:** `input` is `null`.

**Exception `T:System.InvalidOperationException`:** The input cannot be applied because the scoped Preview is inactive, the output is unavailable or stale, or the test does not own virtual focus.

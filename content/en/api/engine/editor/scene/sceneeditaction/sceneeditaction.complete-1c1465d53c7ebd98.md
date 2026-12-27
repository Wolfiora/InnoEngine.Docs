---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1c1465d53c7ebd98b28296fde9e64d463bd70f5b250cd2d96110fff5235990d5
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEditAction`1.Complete(System.Threading.Tasks.ValueTask{Inno.Editor.Scene.SceneEditResult},Inno.Editor.Interactions.EditorObjectReference[])
title: SceneEditAction<TArgument>.Complete
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 86d792e5e74a6d040ad43bd45ec167852a3e5eb5c6ef1bebb7ba17bcd816ce66
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `edit`:** The authoritative edit outcome.

**Parameter `targets`:** The exact references to return on success, or null to use the created references.

## Returns

The final result, or a pending result with its completion.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34c6ca740e0ef95bb3c89a1a16f074511c413a62f7efc732fac7ada012713b30
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetPropertiesAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.ScenePropertyAssignment},System.Threading.CancellationToken)
title: SceneEdits.SetPropertiesAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 2f47da4681bbccb94e352057995a0ce28ca5c46d7f40bbadb1b01177d00656b2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Distinct snapshots returned by SceneQueries.

**Parameter `assignments`:** Stable property names and neutral values in application order.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The owning world's authoritative result.

## Remarks

In Play, each replacement requires an editable projected property and its exact observed value. For mixed Play values, pair one replacement per selected target using ScenePropertyAssignment.targetID. Play accepts only whole values and does not reveal new properties within a batch.

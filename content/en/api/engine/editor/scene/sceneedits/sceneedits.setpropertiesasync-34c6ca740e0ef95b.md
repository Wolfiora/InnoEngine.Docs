---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.34c6ca740e0ef95bb3c89a1a16f074511c413a62f7efc732fac7ada012713b30
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetPropertiesAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.ScenePropertyAssignment},System.Threading.CancellationToken)
title: SceneEdits.SetPropertiesAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: c56553a870c339b4656e0aa976b171a512cdea9bb639beabc0f59002a2a41383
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

While Play is paused, each replacement requires an editable projected property and its exact observed value. For mixed Play values, pair one replacement per selected target using ScenePropertyAssignment.targetID. Play accepts only whole values and does not reveal new properties within a batch.

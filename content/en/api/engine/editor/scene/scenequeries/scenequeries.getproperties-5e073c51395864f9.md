---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5e073c51395864f9ac772b5edb728bd478bdddf372bd982a89ddaf4776447bd4
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.GetProperties(Inno.Editor.Interactions.EditorObjectReference,System.Int32,System.Int32)
title: SceneQueries.GetProperties
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: e38e8cf1bbf3e6c093dff4cb2a81aeee80175c83e2eced53e107086674e0d431
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reference`:** Exact current scene, object, component or system identity.

**Parameter `offset`:** Non-negative number of readable properties to skip.

**Parameter `count`:** Maximum page size, from one through one thousand.

## Returns

Owned property descriptions. Use the first contract's name and json in a ScenePropertyAssignment. Capture failures are reported per property, while stale targets and retirement barriers reject the query.

## Remarks

Core serialization metadata selects readable properties. Properties that Inspector conditions currently hide are included with `P:Inno.Editor.Inspection.InspectionPropertyState.isVisible` false and the members their conditions read, so a caller can discover them and assign their prerequisites first. Inspection annotations determine editability. A scene reference token contains its exact runtime address and persistent identity; asset tokens contain persistent asset and stable type identities. Assignment resolves them in the current property owner.

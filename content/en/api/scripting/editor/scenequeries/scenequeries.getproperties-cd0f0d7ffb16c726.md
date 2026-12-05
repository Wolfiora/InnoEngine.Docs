---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cd0f0d7ffb16c726dbb4f27a98d367dfeea11c6b81bee909135b74d120e52b0f
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.GetProperties(InnoEditor.Interactions.EditorObjectReference,System.Int32,System.Int32)
title: SceneQueries.GetProperties
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 7d4a5b86610459a29c6e93a92d8752ffc5f7314842f58da2478e2e8e5ccc7932
apiScope: Editor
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

Core serialization metadata selects readable properties. Properties that Inspector conditions currently hide are included with `P:InnoEditor.Inspection.InspectionPropertyState.isVisible` false and the members their conditions read, so a caller can discover them and assign their prerequisites first. Inspection annotations determine editability. A scene reference token contains its exact runtime address and persistent identity; asset tokens contain persistent asset and stable type identities. Assignment resolves them in the current property owner.

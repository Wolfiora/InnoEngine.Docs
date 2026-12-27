---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5e073c51395864f9ac772b5edb728bd478bdddf372bd982a89ddaf4776447bd4
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.GetProperties(Inno.Editor.Interactions.EditorObjectReference,System.Int32,System.Int32)
title: SceneQueries.GetProperties
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 4567e76905c97bbf4d872da0efe6e5b0384855ce6231f05ccc4328fd93be4223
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

Hidden fields remain discoverable. Visibility controls default presentation only. Check `P:Inno.Editor.Scene.ScenePropertySnapshot.canWrite` for permission. Unresolved conditions leave the field visible with a diagnostic in its tooltip. Use ReadPropertiesAsync to await computed conditions. For Play targets this only reads the last published property page. It returns an empty page until a sample arrives. A scene reference token contains its exact runtime address and persistent identity; asset tokens contain persistent asset and stable type identities. Assignment resolves them in the current property owner.

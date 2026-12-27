---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3a328fa681752ae0926d695c7e614ec0a7491b9f3837e7f1d78203728a4ad8d3
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.CaptureProperty(Inno.Scene.EngineObject,System.String,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.CaptureProperty
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 42712e54a9b3179c973111e22459eaa0ea8fe28bd4899c9e8842962d5b899021
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The live scene object containing the property.

**Parameter `propertyName`:** The exact serialized member key.

**Parameter `serialization`:** The serialization registry that owns the active converter generation.

**Parameter `assets`:** The resolver used to preserve canonical asset references in captured values.

## Returns

Neutral bytes that can be restored into the same logical object identity.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `target` is `null`.

**Exception `T:System.ArgumentException`:** Thrown when `propertyName` is empty or unknown.

**Exception `T:System.InvalidOperationException`:** Thrown when the target is destroyed or not owned by a loaded scene.

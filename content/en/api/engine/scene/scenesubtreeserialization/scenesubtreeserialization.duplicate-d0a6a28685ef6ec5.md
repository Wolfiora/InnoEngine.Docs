---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d0a6a28685ef6ec5d1433880a0672144f05064b36c9073b470a30eabb73eb4d9
symbol: engine:Inno.Scene:M:Inno.Scene.SceneSubtreeSerialization.Duplicate(Inno.Scene.GameObject,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: SceneSubtreeSerialization.Duplicate
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: dac9b2e1cbfa32b4e4090cc814725dda40806af121073bf8f2da8e6bc2715762
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `root`:** The live subtree root to duplicate.

**Parameter `serialization`:** The serialization registry that owns the active converter generation.

**Parameter `assets`:** The asset-reference resolver used to capture and restore referenced asset identities.

## Returns

The duplicate root, placed directly after the source under the same parent.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when an argument is `null`.

**Exception `T:System.InvalidOperationException`:** Thrown when the root is destroyed or detached.

## Remarks

References between objects inside the subtree point at their duplicates; references to other objects in the scene are kept.

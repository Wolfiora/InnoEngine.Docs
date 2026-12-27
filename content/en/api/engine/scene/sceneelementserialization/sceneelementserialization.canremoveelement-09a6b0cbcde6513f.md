---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.09a6b0cbcde6513fdf80062fd93d93871a93cefe6689e5690f8b678802ff0bb9
symbol: engine:Inno.Scene:M:Inno.Scene.SceneElementSerialization.CanRemoveElement(Inno.Scene.EngineObject,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: SceneElementSerialization.CanRemoveElement
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 2a9e0b4e64d2e802291b1f66bbb5041317093536567b2cedf378ac9cef4426c6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The component or system to exclude from the retained graph.

**Parameter `serialization`:** The scene owner's active serialization registry.

**Parameter `assets`:** The scene owner's asset resolver.

## Returns

False when removal is prohibited or retained state cannot be serialized without the element.

## Remarks

Run on the scene owner thread. Nonserialized references held by scripts are outside this check.

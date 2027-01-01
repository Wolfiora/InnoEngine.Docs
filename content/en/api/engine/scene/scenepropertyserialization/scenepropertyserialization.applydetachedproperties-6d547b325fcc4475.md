---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6d547b325fcc4475c1e638dc844b768c17a5c52a376d9d7949e626f99189049d
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.ApplyDetachedProperties(Inno.Scene.EngineObject,System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyDictionary{System.String,System.Type},Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver,System.Collections.Generic.IReadOnlyDictionary{System.Guid,System.Guid},System.Boolean)
title: ScenePropertySerialization.ApplyDetachedProperties
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: e013fcb3eea039eddad2d4e7fae3f29d7cf784784013389912733d76209c0ab9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Detached component or system in its owning scene.

**Parameter `state`:** Complete property snapshot for the replacement.

**Parameter `types`:** Property types known to the active editor generation.

**Parameter `serialization`:** Registry providing the current asset and object converters.

**Parameter `assets`:** Reference resolver for the current scene.

**Parameter `assetTypes`:** Complete opaque field dependencies from the script owner, or null if opaque references have not been recomputed.

**Parameter `preserveDependencies`:** Retains dependencies of opaque fields retired from the active declaration.

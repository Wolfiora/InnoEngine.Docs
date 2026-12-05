---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.96982a2704a305d9a1f437ce0c530060f7f6431f0c0207e1f52c485e45b4d76e
symbol: engine:Inno.Scene:M:Inno.Scene.SceneAsset.Restore(Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: SceneAsset.Restore
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 3685b7ef4e7aa9a6cb8c018c8bd168863a363756ee658eebc80f69032c8e493e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `serialization`:** The owning serialization registry whose active generation resolves scene declarations.

**Parameter `assets`:** The owning asset resolver preserving canonical references and dependencies.

## Returns

An unloaded scene owned by the caller, with fresh runtime addresses and the original persistent identities. Load or unload it through its scene owner before releasing the world.

## Remarks

Call on the current world's owner thread. Existing identity conflicts reject restoration; they never replace live content. Use Instantiate when creating another independent instance of the same asset, such as a game or isolated preview copy.

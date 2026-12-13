---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6034c0a018f84549a299e92dbb195c6947ea2f43c7f1fa71c5fd5359784ccdc9
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorScenePlayMode.BeginPlayMode(Inno.Runtime.RuntimeSession,System.Func{System.Guid,System.ReadOnlyMemory{System.Byte},System.ReadOnlyMemory{System.Byte}})
title: IEditorScenePlayMode.BeginPlayMode
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 1bcb7663f3d845e6b097d9e1127b099ffab3da58612dde21ec3ced44e882204b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `runtimeSession`:** The isolated Play Mode session that receives the immutable start snapshot and owns editor-side operations performed against the runtime copies.

**Parameter `inspectObject`:** Optional remote Play owner. Empty input reads an object's properties. Nonempty input applies property changes. The owner must reject unavailable objects by throwing and remain available until the lease is released.

## Returns

A lease that presents the runtime copies to editor features, prevents their persistence, and restores the Edit presentation when disposed.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `runtimeSession` is null.

**Exception `T:System.InvalidOperationException`:** Thrown when another Play Mode lease is active, the target world is not empty, or the snapshot cannot be materialized atomically.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb608599b137de8f54fe86806526fcccb0381a19c20f3f58256b07a6a30012fc
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorSceneWorkspace.CapturePreview(Inno.Scene.GameScene,Inno.Core.Serialization.SerializationSnapshot)
title: IEditorSceneWorkspace.CapturePreview
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 27a8a121e992df2c022e0a03106be5931f2ce3e05d7cad83acf52e9f752562b8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** A loaded authoring scene.

**Parameter `previous`:** Optional previous capture of this scene. Unchanged values reuse its immutable nodes.

## Returns

A generation-independent snapshot. Reference equality with the prior capture permits reuse of its encoding.

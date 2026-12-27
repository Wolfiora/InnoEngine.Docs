---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6a7c226a38eca018aeb7c2ffddad2fbb707c07dbd3a07017fd20e9117b0eb416
symbol: scripting:Inno.Editor.Scene:T:InnoEditor.Scene.SceneEditBatch
title: SceneEditBatch
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: b34a4e249c9d275f5cfd1eafe459f4f4a3ffe90974cb6001db2375f56c899240
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Build and submit on the Editor thread. An object metadata change can include one activation in either order. The owner validates both before applying metadata and then activation. Other supported groups include property replacements, initialized creation and ordered moves. Empty or incompatible combinations are refused before mutation.

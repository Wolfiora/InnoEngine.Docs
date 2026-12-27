---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a798ac6dcbdec4656e1c962555f26e80d6cdbad7c61f688b339676af32308a02
symbol: engine:Inno.Editor.Scene:T:Inno.Editor.Scene.SceneEditBatch
title: SceneEditBatch
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: f417508105e24e120d02a1e97f31f9439689a88988c8fd9e913bd89696067800
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Build and submit on the Editor thread. An object metadata change can include one activation in either order. The owner validates both before applying metadata and then activation. Other supported groups include property replacements, initialized creation and ordered moves. Empty or incompatible combinations are refused before mutation.

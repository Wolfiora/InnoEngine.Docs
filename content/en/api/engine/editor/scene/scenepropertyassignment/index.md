---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8ba5fc229dd830f54bbdec9ba91fcd434abd55696f0a76db9cbc4da970de7ce1
symbol: engine:Inno.Editor.Scene:T:Inno.Editor.Scene.ScenePropertyAssignment
title: ScenePropertyAssignment
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: ce61c2b24f0d6c999b287bd9be5de5f49d5fedd62077005a5e9cfc204227b5ed
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This mutable request value belongs to its caller. CreateRequest copies it through Core Serialization before queueing or sharing it. Obtain encoded values through SceneEdits.CreatePropertyAssignment, or supply JSON using the property query's contract. Execution revalidates the current property before changing any target.

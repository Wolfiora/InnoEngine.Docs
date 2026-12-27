---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b14e817e2eb29e8ce608bb554caa264eb15437a53204ac183b9c6ac31458ca15
symbol: scripting:Inno.Scene:P:InnoEngine.Scene.GameBehavior.enabled
title: GameBehavior.enabled
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: 24e050974f407e34761b7fdc9f924fc8275eface84141a632d12c1f36c241b4a
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when attempting to disable the mandatory `T:InnoEngine.Scene.Transform`.

## Remarks

Changing this value while the component belongs to a loaded scene immediately reconciles `M:InnoEngine.Scene.GameBehavior.OnEnable` and `M:InnoEngine.Scene.GameBehavior.OnDisable` against hierarchy activation.

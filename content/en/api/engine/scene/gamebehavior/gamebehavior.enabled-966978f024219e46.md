---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.966978f024219e46c33356af53b8eae8f1b1d67d64d0a949815dad1679af63c2
symbol: engine:Inno.Scene:P:Inno.Scene.GameBehavior.enabled
title: GameBehavior.enabled
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 91791e8e63043123744dc664e9010f45daff641d9e95d4f56c1bc5b01b1fba91
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when attempting to disable the mandatory `T:Inno.Scene.Components.Transform`.

## Remarks

Changing this value while the component belongs to a loaded scene immediately reconciles `M:Inno.Scene.GameBehavior.OnEnable` and `M:Inno.Scene.GameBehavior.OnDisable` against hierarchy activation.

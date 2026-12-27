---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.scene.168352cd50f38424
symbol: engine:Inno.Scene:T:Inno.Scene.GameScene
title: GameScene
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 13831f362d4726be7bbc9e09d6044d59ab75598706e8444eed0b0b5598ebf286
contracts:
- project.inno-scene#scene-ownership-contract

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

Create and remove members within the owning session's execution scope. Scene-wide object and component queries expose committed additions after the current scene lifecycle stage. References to removed members become unavailable immediately. The returned members expose live values on the owner thread.

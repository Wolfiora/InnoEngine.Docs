---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.scene.runtime-script.7c02ecf7c0e73291
symbol: scripting:Inno.Scene:T:InnoEngine.Scene.GameScene
title: GameScene
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: c5d9b0d1c283e352fb75af885dcaf57584a4a771dbc37368d23d9e893cfbd5a8
apiScope: Runtime
contracts:
- manual.scripting.use-script-api
- project.inno-scene#scene-ownership-contract

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

Create and remove members within the owning session's execution scope. Scene-wide object and component queries expose committed additions after the current scene lifecycle stage. References to removed members become unavailable immediately. The returned members expose live values on the owner thread.

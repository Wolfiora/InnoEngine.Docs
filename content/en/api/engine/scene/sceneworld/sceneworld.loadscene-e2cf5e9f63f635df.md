---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e2cf5e9f63f635df855290b207f87ca814c066fae956389d2ee22b48070dfb2a
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.LoadScene(Inno.Scene.GameScene)
title: SceneWorld.LoadScene
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: ee4fca0eb6cdfa342cf151051380c91722f6f292fe43a3b85526c8ecdf3cfa1a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load.

## Remarks

A new scene is initialized before publication. Activation failure preserves the previous set. Failure retiring an old scene is reported after the new scene has become active.

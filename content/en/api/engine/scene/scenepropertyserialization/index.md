---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.scene.a387628292985037
symbol: engine:Inno.Scene:T:Inno.Scene.ScenePropertySerialization
title: ScenePropertySerialization
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 72270b753ac2344d30ada1edffd5a7450564c9d5c46302c09d1b8fcc65360c1c
contracts:
- project.inno-scene#scene-ownership-contract

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

Each operation borrows its owning Core identity domain and resolves current references within that scene. Property access does not enumerate unrelated scene objects. Complete graph and prefab operations keep their explicit frozen local-identity boundaries. Asset references retain the supplied resolver context.

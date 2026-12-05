---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a3885cab45e7ed893029c3ef4e59c3de5970abd16136a74c4132b1d7ac7d602c
symbol: engine:Inno.Editor.Scene:T:Inno.Editor.Scene.SceneQueries
title: SceneQueries
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 60c81fa8252fb7c06d0838970c1b9d8c80728a89e0a1480648cb1d88f5015a95
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Use on the Editor owner thread while this module is active. Queries pin the current type generation, never open documents or record History, and reject retired or foreign identities without rebinding by name. Results remain readable after edits or shutdown. Refresh between pages if the scene changes.

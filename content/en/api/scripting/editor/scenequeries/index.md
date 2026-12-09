---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f4409c5615ccb2c9ac7cb55b0fe9af9b8ecb38970bc98e64e35cfa2ee8bb26e3
symbol: scripting:Inno.Editor.Scene:T:InnoEditor.Scene.SceneQueries
title: SceneQueries
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 9f65add8af6e4de37ce20828659c7d5422b5bba3f5c47037be2071290d31f1de
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Use on the Editor owner thread while this module is active. Queries pin the current type generation, never open documents or record History, and reject retired or foreign identities without rebinding by name. Results remain readable after edits or shutdown. Refresh between pages if the scene changes.

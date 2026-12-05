---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f4409c5615ccb2c9ac7cb55b0fe9af9b8ecb38970bc98e64e35cfa2ee8bb26e3
symbol: scripting:Inno.Editor.Scene:T:InnoEditor.Scene.SceneQueries
title: SceneQueries
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: fcf73bcd10491993255b3e21b3cc3f8e5c88f5abc39a23c1cb3b334936eb4a93
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Use on the Editor owner thread while this module is active. Queries pin the current type generation, never open documents or record History, and reject retired or foreign identities without rebinding by name. Results remain readable after edits or shutdown. Refresh between pages if the scene changes.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1e4468f2d2d1c76c24f8ae16e7102c2cdc1924974df553507d6ad7c0fa3f0392
symbol: engine:Inno.Editor.Scene:T:Inno.Editor.Scene.IEditorRuntimeWorlds
title: IEditorRuntimeWorlds
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 33cbcc4c3998d08151761b5e5ae8af39dad36d550be8e3726b3f77547f0f15ce
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A registered world is readable through the same scene, object, component, system and property queries as the presented scene world. Its scenes are not editable through authoring actions and never enter History or persistence. Use on the Editor owner thread; dispose the registration before the session retires.

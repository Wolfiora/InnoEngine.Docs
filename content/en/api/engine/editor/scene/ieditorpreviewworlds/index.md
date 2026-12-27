---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.961c3e0307e809e196bcff789d524dc836567b792497e892626f3040193921fb
symbol: engine:Inno.Editor.Scene:T:Inno.Editor.Scene.IEditorPreviewWorlds
title: IEditorPreviewWorlds
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 21b757aa471aa582cf23574d0fd7f3a278090ca16e2c29c6c6ab1d7edd34eee6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A registered world is readable through the same scene, object, component, system and property queries as the presented scene world. Its scenes are not editable through authoring actions and never enter History or persistence. Use on the Editor owner thread; dispose the registration before the session retires.

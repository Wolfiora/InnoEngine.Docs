---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a060d4e1f456279062aa85f7b9ba29f856fb389a36a3fa28a04d3fdb3dcd8dc0
symbol: scripting:Inno.Editor.Scene:T:InnoEditor.Scene.ScenePropertyAssignment
title: ScenePropertyAssignment
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 5a9d8bb2af9cba6e5bddd2601e55287bf422b0a530c99446d4779c5159616671
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This mutable request value belongs to its caller. CreateRequest copies it through Core Serialization before queueing or sharing it. Obtain encoded values through SceneEdits.CreatePropertyAssignment, or supply JSON using the property query's contract. Execution revalidates the current property before changing any target.

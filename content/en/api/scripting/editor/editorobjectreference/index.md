---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5c2c9b752c10d8604f197b5c415199cb8a9c167d24ed6ae85d7d8ba8c4f5f348
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorObjectReference
title: EditorObjectReference
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 1cf0f26efeb3bc69f69a60c78e4c89bdd0c6ef61cf32f327debf43eeee0e62c8
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The runtime address is scoped to its owning editor session. The persistent identity supports explicit identity recovery after Undo or reload; it never authorizes automatic name-based rebinding. A transport must validate its session before resolving this value.

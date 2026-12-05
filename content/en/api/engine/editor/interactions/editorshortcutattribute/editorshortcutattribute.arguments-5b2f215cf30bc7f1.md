---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5b2f215cf30bc7f104c12ba695c78859ec22a6ca5c74d38a7e8241914a8203d8
symbol: engine:Inno.Editor.Interactions:P:Inno.Editor.Interactions.EditorShortcutAttribute.arguments
title: EditorShortcutAttribute.arguments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: aa37ad79caf91b960b3cb83796b882e3203b6d0cb4495de0fb0ab33db5c2de96
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The type must derive from EditorShortcutArguments. It only reads input on the workspace thread; the selected EditorAction still owns validation and execution. Null binds an argumentless action. A host that lacks the provider's constructor services omits this binding while keeping the action callable.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.739c700c39fb06e775f922af20883014bcbbfacb29abeea744d8306c08c6e380
symbol: scripting:Inno.Editor.Interactions:P:InnoEditor.Interactions.EditorShortcutAttribute.arguments
title: EditorShortcutAttribute.arguments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: a61749d3549bb554c26fca30eefae56c1bcf0b96de6cf6b0d49fe1e19597c341
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The type must derive from EditorShortcutArguments. It only reads input on the workspace thread; the selected EditorAction still owns validation and execution. Null binds an argumentless action. A host that lacks the provider's constructor services omits this binding while keeping the action callable.

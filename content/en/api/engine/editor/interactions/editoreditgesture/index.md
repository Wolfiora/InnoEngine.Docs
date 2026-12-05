---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.interactions.dd3aee67fe8793e9
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorEditGesture
title: EditorEditGesture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 213626d4776a1341e6429904d7be579382f3164d70bc58d359c7f48ae23024fe
contracts:
- api.projects.inno-editor-interactions#generation-and-lifetime-contracts

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

Use on the workspace owner thread. Every update is an ordinary action in one reversible edit. Retired generations invalidate the operation; disposal releases the client after pending rollback succeeds.

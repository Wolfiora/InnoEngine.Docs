---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.interactions.editor-script.288c350b936a53d7
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorEditGesture
title: EditorEditGesture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 27f7dc9feada4bb204ed351d6ad4271ab4a48156ce7d6d6c200c663a8783076c
apiScope: Editor
contracts:
- api.projects.inno-editor-interactions#generation-and-lifetime-contracts
- manual.scripting.use-script-api

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

Use on the workspace owner thread. Every update is an ordinary action in one reversible edit. Retired generations invalidate the operation; disposal releases the client after pending rollback succeeds.

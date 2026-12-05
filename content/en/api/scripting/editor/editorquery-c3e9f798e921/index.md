---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c3e9f798e921f2087a26c4e89d3fd54c0f4423b34221e5cadbcf39e2bec5f791
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorQuery
title: EditorQuery
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 4dd2ed42b07cf4d3b57d835af1109edbd3b29e44f17aef0a4e5d29cd4d65fe3e
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Queries run on the Editor owner thread, must not record History, open documents or change domain state, and return independently owned neutral snapshots that remain readable after later edits or plugin retirement. Derive from ``T:InnoEditor.Interactions.EditorQuery`1`` or ``T:InnoEditor.Interactions.EditorQuery`2``.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a79b0a27e8e17b802f0736a2ca1929e8835ee9969d1f5a9f890de759371a495c
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionResult.Pending(System.Threading.Tasks.Task{InnoEditor.Interactions.EditorActionResult})
title: EditorActionResult.Pending
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 57e201a2bd063f83150453c13e12ae5e5c054692609e42dbc7833fcd9f110367
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `completion`:** The owner-thread task producing the final result; it must not produce another running result.

## Returns

A running result that transports wait on until `completion` finishes.

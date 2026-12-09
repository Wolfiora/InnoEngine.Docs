---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6488a19645d3fa1f2c1223251b4304364947ebfb0abe4d8914f2b8dff04b9949
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContentPanel.OnClose(InnoEditor.Interactions.EditorContext)
title: EditorContentPanel.OnClose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: fd9f7775698f9350d4d3bc7ab91c7c222509df11ec014d409071a391d2cda937
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The borrowed owner-thread context; scene and feature services are still available.

## Remarks

Dispose panel-owned previews and action clients here. Throw RetirementPendingException when work has not drained, retaining unfinished resources for the next attempt. Do not repeat completed cleanup steps. This also compensates partial OnOpen failure and never depends on another rendered frame.

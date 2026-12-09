---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d77b9e3c09d115bf163587c76ab25e4280c156d3a62e42fdb475eaf387634730
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.OnClose(InnoEditor.Interactions.EditorContext)
title: EditorPanel.OnClose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 8873f4c055d40cde635d269ff19e744b015007f72d0dc652fc16e390bf6f585b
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

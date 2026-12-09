---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ce3d863387101fd6293f1e11ae84b61c6854a5fb4b5febdb326b743e5041d055
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.OnClose(Inno.Editor.Interactions.EditorContext)
title: EditorPanel.OnClose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e40f70b72151e6834d28cb3d795c3a873566758af6700dd26566efd904406f6a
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

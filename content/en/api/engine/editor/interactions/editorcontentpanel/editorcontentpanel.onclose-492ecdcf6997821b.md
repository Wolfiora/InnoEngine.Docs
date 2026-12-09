---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.492ecdcf6997821b593cc50c9bc246c0acb551964e58045a2b9d88e012db61b0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContentPanel.OnClose(Inno.Editor.Interactions.EditorContext)
title: EditorContentPanel.OnClose
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 3a5e908ac4d11522f4f1ebb205d0bfecdd885deb6ce0e1a48aa85f787ce30378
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dd9646dccb8b6bb32d3e8ab531b4fd33266d21fbd184d31ba48c9dabf628f541
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorPanel.OnClose(Inno.Editor.Core.EditorContext)
title: EditorPanel.OnClose
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: dea3f1e2a4031a80a8c55e36a0a1ce454e9419d22d33307fe7b4c470e86285a2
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

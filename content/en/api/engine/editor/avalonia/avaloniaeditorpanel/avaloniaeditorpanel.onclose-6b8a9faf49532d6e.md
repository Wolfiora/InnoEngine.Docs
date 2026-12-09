---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6b8a9faf49532d6e82a3d0c0b80f2a37a8d33fbc707b4c38d218d9c8b62e2729
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorPanel.OnClose(Inno.Editor.Interactions.EditorContext)
title: AvaloniaEditorPanel.OnClose
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 12a2539fbc7a9dd5f4d9c6c0a85caa400f06acc9e31a3f17b172928bc161809b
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

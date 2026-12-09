---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2fc292a2a4dd023a81dfac71e36db3e28ccc17a0f76ba0a8dcb42166d02c98ee
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorPanel.OnOpen(Inno.Editor.Interactions.EditorContext)
title: AvaloniaEditorPanel.OnOpen
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 5b8c3a984517f524666ccc6230ba178b616b27a6303eacd4bf57e55968eb51e5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The borrowed owner-thread Editor context.

## Remarks

Create panel-owned action clients and previews here. Opening again starts a new interval. If this callback fails, OnClose compensates partially acquired resources before detachment.

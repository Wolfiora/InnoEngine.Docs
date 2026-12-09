---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1ce9c6284d3a6b79531232abc0c76806857cbb85129d696f819f15fb670280df
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.OnOpen(Inno.Editor.Interactions.EditorContext)
title: EditorPanel.OnOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 406a3522a1e561db30ae5d12291540442c502a2797e768f12827a86d9f373b08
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

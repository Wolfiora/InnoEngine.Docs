---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8084b3475fadba6e93121b6ca8763d40f33209d06d0775afceee3664b8c1d502
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorPanel.OnOpen(Inno.Editor.Core.EditorContext)
title: EditorPanel.OnOpen
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: 1d97af8236ddf0d27768ef3587c367369d3f1bb5202c9ef52ff07c759119a161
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

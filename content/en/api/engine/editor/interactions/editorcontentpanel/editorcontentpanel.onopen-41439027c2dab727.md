---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.41439027c2dab727ca35206ee8b6969488fcbf2a4ad7069a0fd2d9f1e705ebb8
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContentPanel.OnOpen(Inno.Editor.Interactions.EditorContext)
title: EditorContentPanel.OnOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: db8be34faf132f8080c724f4c5509b69aa1eb4d1ba1dfaae3b4fd8764b2f2f36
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

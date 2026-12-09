---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a89049224f5d9bb8fd331a7df14ced84d379a7b22e73cdb93760a8a2a975bd85
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.OnDetach(Inno.Editor.Interactions.EditorContext)
title: EditorPanel.OnDetach
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d8d4490e4a85317ad584f0aff49ef2df0cb5da55cc00f66676f4c5420ec2cd74
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being detached.

## Remarks

This includes failed attachment compensation. Retain unfinished resources when throwing RetirementPendingException and avoid repeating completed cleanup steps on the next attempt.

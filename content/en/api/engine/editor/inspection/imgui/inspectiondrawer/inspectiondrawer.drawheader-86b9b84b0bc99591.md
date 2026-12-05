---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.86b9b84b0bc995916e0a2a97be324dc3984ce40f843ab34d4ddb41748261afaa
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawer`1.DrawHeader(Inno.Editor.Inspection.ImGui.InspectionDrawContext,`0)
title: InspectionDrawer<TTarget>.DrawHeader
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 22b7ff2a21c00acb575fd88ff6991cd6243d0f3b9d31737ef7a314dbe3258e5a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active Inspector drawing context.

**Parameter `target`:** The strongly typed target being inspected.

## Remarks

The callback is clipped to one header row. Implementations should keep all controls on the current line and must not begin another window, child, table, or popup.

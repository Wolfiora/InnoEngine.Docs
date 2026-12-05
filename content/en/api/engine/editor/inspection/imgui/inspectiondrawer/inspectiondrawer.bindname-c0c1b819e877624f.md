---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0c1b819e877624ffd46f6e9cd07ca0176197f0971b7ae2b2415b96e455c0a72
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawer`1.BindName(Inno.Editor.Inspection.ImGui.InspectionDrawContext,`0)
title: InspectionDrawer<TTarget>.BindName
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 8be4bb893e21fae20c4fec11da2f1d2f6a729e9e9fa87eca106d3fb0352f4980
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active Inspector drawing context.

**Parameter `target`:** The strongly typed target being inspected.

## Returns

The current target name and a callback that accepts a requested replacement name, or `null` for the callback when the name is read-only.

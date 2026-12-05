---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d00922d4880595f904999bb19d19deb54347419fd148d34f977c0f07c0c071dc
symbol: scripting:Inno.Editor.Inspection.ImGui:M:InnoEditor.Inspection.ImGui.InspectionDrawer`1.DrawHeader(InnoEditor.Inspection.ImGui.InspectionDrawContext,`0)
title: InspectionDrawer<TTarget>.DrawHeader
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: editor-script
sourceFingerprint: ee40fc8f99bc4e5598381d41e3bfac30c16a4ec328a344e2f421a8c227f4f4c8
apiScope: Editor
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

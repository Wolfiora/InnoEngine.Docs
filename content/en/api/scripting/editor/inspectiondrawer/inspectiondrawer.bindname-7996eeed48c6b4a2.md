---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7996eeed48c6b4a2ee266331f1ef6bd3c762b8149d8261bf5cca3134433e4fca
symbol: scripting:Inno.Editor.Inspection.ImGui:M:InnoEditor.Inspection.ImGui.InspectionDrawer`1.BindName(InnoEditor.Inspection.ImGui.InspectionDrawContext,`0)
title: InspectionDrawer<TTarget>.BindName
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: editor-script
sourceFingerprint: 804c12adbe481fa50778c40183c1568d07c7b3ca25f7d73f99b5bac2c584f6dc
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

## Returns

The current target name and a callback that accepts a requested replacement name, or `null` for the callback when the name is read-only.

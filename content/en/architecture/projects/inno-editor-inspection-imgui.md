---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-inspection-imgui
symbol: project:Inno.Editor.Inspection.ImGui
title: Inno.Editor.Inspection.ImGui
kind: project
owners:
- Inno.Editor.Inspection.ImGui
sourceFingerprint: 0277079eaa393e35367ea5d82075ceab5a066b9531652f63142e2320e502b6ba
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.Inspection.ImGui

## Source contracts

### Inno.Editor.Inspection.ImGui.IInspectionDrawer (engine)

Defines the runtime bridge used to render a discovered inspection drawer.

### Inno.Editor.Inspection.ImGui.IInspectionIconProvider`1 (engine)

Resolves a presentation icon for inspected targets owned by another editor feature.

### Inno.Editor.Inspection.ImGui.IInspectorAttributeDrawer (engine)

Extends serialized-property presentation with reusable attribute-driven behavior.

### Inno.Editor.Inspection.ImGui.IPropertyDrawer (engine)

Draws and optionally edits one serialized property value.

### Inno.Editor.Inspection.ImGui.InspectionDrawContext (engine)

Provides services and state to an inspector drawer.

### Inno.Editor.Inspection.ImGui.InspectionDrawerAttribute (engine)

Associates an inspector drawer with a selected target type.

### Inno.Editor.Inspection.ImGui.InspectionDrawerFactory (engine)

Creates one discovered inspection drawer through the owning editor composition root.

### Inno.Editor.Inspection.ImGui.InspectionDrawerRegistry (engine)

Discovers and resolves inspection drawers through the active type catalog.

### Inno.Editor.Inspection.ImGui.InspectionDrawer`1 (engine)

Provides the target-specific header presentation and body drawing behavior for an inspected target.

### Inno.Editor.Inspection.ImGui.InspectorAttributeDrawContext (engine)

Carries the mutable presentation state of one attribute-annotated Inspector property.

### Inno.Editor.Inspection.ImGui.InspectorAttributeDrawerAttribute (engine)

Associates an Inspector attribute drawer with an attribute type.

### Inno.Editor.Inspection.ImGui.InspectorAttributeDrawerRegistry (engine)

Discovers generation-aware Inspector attribute drawers and applies them in declaration order.

### Inno.Editor.Inspection.ImGui.PropertyDrawContext (engine)

Encapsulates one editable property path and its drawing services.

### Inno.Editor.Inspection.ImGui.PropertyDrawerAttribute (engine)

Associates a property drawer with a declared property type.

### Inno.Editor.Inspection.ImGui.PropertyDrawerRegistry (engine)

Discovers and resolves serialized property drawers through the active type catalog.

### Inno.Editor.Inspection.ImGui.SerializedPropertyRenderer (engine)

Resolves drawers and renders serialized property paths with isolated error handling.

### InnoEditor.Inspection.ImGui.IInspectionIconProvider`1 (Editor)

Resolves a presentation icon for inspected targets owned by another editor feature.

### InnoEditor.Inspection.ImGui.IInspectorAttributeDrawer (Editor)

Extends serialized-property presentation with reusable attribute-driven behavior.

### InnoEditor.Inspection.ImGui.IPropertyDrawer (Editor)

Draws and optionally edits one serialized property value.

### InnoEditor.Inspection.ImGui.InspectionDrawContext (Editor)

Provides services and state to an inspector drawer.

### InnoEditor.Inspection.ImGui.InspectionDrawerAttribute (Editor)

Associates an inspector drawer with a selected target type.

### InnoEditor.Inspection.ImGui.InspectionDrawer`1 (Editor)

Provides the target-specific header presentation and body drawing behavior for an inspected target.

### InnoEditor.Inspection.ImGui.InspectorAttributeDrawContext (Editor)

Carries the mutable presentation state of one attribute-annotated Inspector property.

### InnoEditor.Inspection.ImGui.InspectorAttributeDrawerAttribute (Editor)

Associates an Inspector attribute drawer with an attribute type.

### InnoEditor.Inspection.ImGui.PropertyDrawContext (Editor)

Encapsulates one editable property path and its drawing services.

### InnoEditor.Inspection.ImGui.PropertyDrawerAttribute (Editor)

Associates a property drawer with a declared property type.

### InnoEditor.Inspection.ImGui.SerializedPropertyRenderer (Editor)

Resolves drawers and renders serialized property paths with isolated error handling.


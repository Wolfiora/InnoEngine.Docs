---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b0ef31c64c9503e5ad70bb0cd38d325fc1d6486fdb159efde241e9d245d47a90
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.SerializedPropertyRenderer.#ctor(Inno.Editor.Inspection.ImGui.PropertyDrawerRegistry,Inno.Editor.Inspection.ImGui.InspectorAttributeDrawerRegistry,Inno.Editor.Interactions.EditorInteractions,Inno.Editor.Inspection.IInspectionPropertyEditService,Inno.Core.Logging.LogRouter)
title: SerializedPropertyRenderer.Constructor
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: eaf0e0396a75db83d47ac5fc6dccd11a958de7e2ce4258d6bc1f03b49c6746d6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `drawers`:** The property drawer registry used for runtime type resolution.

**Parameter `attributes`:** The generation-aware registry that interprets Inspector presentation attributes.

**Parameter `interactions`:** The active editor interaction entry point.

**Parameter `edits`:** The feature-owned service used to apply and record property changes.

**Parameter `logs`:** The host-owned log router used to report isolated drawer failures.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `drawers`, `interactions`, or `edits` is `null`.

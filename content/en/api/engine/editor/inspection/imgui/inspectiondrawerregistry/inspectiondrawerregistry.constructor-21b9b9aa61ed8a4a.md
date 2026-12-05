---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.21b9b9aa61ed8a4a4d4c3b854f670277cdbb69622512e532244b997c7de2e314
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawerRegistry.#ctor(Inno.Editor.Interactions.EditorInteractions,Inno.Editor.Inspection.ImGui.InspectionDrawerFactory,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry)
title: InspectionDrawerRegistry.Constructor
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 1a5905e62cdb18eaad8271ac357ed30ebba2f9a80723cbd113672fac93e95676
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The active editor interaction entry point exposed to draw contexts.

**Parameter `factory`:** The composition-root factory used to construct discovered drawer types and resolve their module-specific dependencies.

**Parameter `types`:** The host-owned type catalog that coordinates drawer generations.

**Parameter `serialization`:** Serialization registry used to expose the selected target's visible properties to custom drawers.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `interactions` or `factory` is `null`.

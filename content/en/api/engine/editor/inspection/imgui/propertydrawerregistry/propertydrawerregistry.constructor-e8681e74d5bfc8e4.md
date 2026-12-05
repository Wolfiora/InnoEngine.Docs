---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e8681e74d5bfc8e41270dc22ec710f8dc7354be7bb5e6c2496ee0210850c10b3
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.PropertyDrawerRegistry.#ctor(Inno.Editor.Interactions.EditorInteractions,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,System.Collections.Generic.IEnumerable{System.Object})
title: PropertyDrawerRegistry.Constructor
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 808240ddbd56acb842b3351aad314c391bbffee39f9e1e599773fb74aaef82db
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The active editor interaction entry point available to property drawer constructors.

**Parameter `types`:** The host-owned type catalog that coordinates drawer generations.

**Parameter `serialization`:** The serialization registry available to structured-object drawers.

**Parameter `drawerServices`:** Additional generation-bound services available to feature-specific drawer constructors.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `interactions` is `null`.

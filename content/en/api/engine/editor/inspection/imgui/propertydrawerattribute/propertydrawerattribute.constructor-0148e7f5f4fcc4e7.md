---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0148e7f5f4fcc4e7f6e709d6c1061250b13c54835fda51ebddca15d6083ce7bb
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.PropertyDrawerAttribute.#ctor(System.Type,System.Boolean,System.Int32)
title: PropertyDrawerAttribute.Constructor
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: c327fad55e80a0485425aaef5b81e3f11620407e886198b7b348d39e1514b3fe
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The declared serialized property type handled by the drawer.

**Parameter `useForChildren`:** Whether the drawer may handle assignable derived property types.

**Parameter `priority`:** The tie-breaking priority after exactness and inheritance distance.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `targetType` is `null`.

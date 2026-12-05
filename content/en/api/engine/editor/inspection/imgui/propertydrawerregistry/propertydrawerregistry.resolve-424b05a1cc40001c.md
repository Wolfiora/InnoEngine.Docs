---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.424b05a1cc40001c66f5b122d6419e64c7c7de81e83d3c415f87ed0d405c9787
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.PropertyDrawerRegistry.Resolve(System.Type)
title: PropertyDrawerRegistry.Resolve
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 3dfcccc0c5730f6aa85fd2d57c9557d557d10925482117ce0a7fde1081968b3f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `propertyType`:** The declared serialized property type to resolve.

## Returns

The most specific registered drawer, or the unsupported-value fallback.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `propertyType` is `null`.

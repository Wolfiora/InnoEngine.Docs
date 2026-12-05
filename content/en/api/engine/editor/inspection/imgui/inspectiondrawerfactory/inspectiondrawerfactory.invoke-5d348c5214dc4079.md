---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5d348c5214dc4079e5fc172245caad7022fbfa7c08a94c318d18674226eede6c
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawerFactory.Invoke(System.Type)
title: InspectionDrawerFactory.Invoke
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 1e99bb4e5c49d6533d584e521a2e407c68c4ff1bcfaf093d2f4fe77e851fbdc6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `drawerType`:** The concrete drawer type selected from the active type catalog.

## Returns

A new drawer instance whose runtime type is `drawerType`.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Implementations may throw when `drawerType` is `null`.

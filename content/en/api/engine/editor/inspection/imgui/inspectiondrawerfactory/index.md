---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7d222ba196f940906a284d752f338701b97cd35a2ccb72643c8b2d6e33c184ea
symbol: engine:Inno.Editor.Inspection.ImGui:T:Inno.Editor.Inspection.ImGui.InspectionDrawerFactory
title: InspectionDrawerFactory
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 4274abfab9d1ffae95e8cb864299b20edf394e6bb5db80a7244484887fd4a6f0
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

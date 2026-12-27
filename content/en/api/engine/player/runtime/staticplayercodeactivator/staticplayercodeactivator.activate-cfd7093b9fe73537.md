---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cfd7093b9fe735376bdc1d85af4cf3e21f7c765668e1e96caab79eda7d8c59a4
symbol: engine:Inno.Player.Runtime:M:Inno.Player.Runtime.StaticPlayerCodeActivator.Activate(Inno.Extensibility.Modules.ModuleHost,Inno.Runtime.GameCodeDeployment)
title: StaticPlayerCodeActivator.Activate
kind: api
owners:
- Inno.Player.Runtime
apiSurface: source-clr
sourceFingerprint: 5bfa04bb13aad1a6262dcf9f59729ec6573ae6ee1f1448ae4a31c690e5b98cbd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `modules`:** The engine-owned module catalog and generation coordinator.

**Parameter `deployment`:** The frozen logical deployment, independent of DLL directories or managed runtime technology.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The runtime manifest does not match the linked code closure.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9bf8a524ae7cb93781f41a85cdf6a29f6b1e76f2c7d2cdb8dca49a5ac4bebe74
symbol: engine:Inno.Extensibility.Modules:M:Inno.Extensibility.Modules.AssemblyCatalogSnapshot.TryGetModule(System.Reflection.Assembly,Inno.Extensibility.Modules.AssemblyModuleInfo@)
title: AssemblyCatalogSnapshot.TryGetModule
kind: api
owners:
- Inno.Extensibility.Modules
apiSurface: source-clr
sourceFingerprint: 8b610aed62984faba91cd674b3d8f21a2e5befdb7767bad5d0b9d4b407414eba
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assembly`:** The assembly whose ownership must match this snapshot.

**Parameter `module`:** Receives copied module metadata without retaining assembly objects, or null for host bootstrap assemblies.

## Returns

Whether the assembly belongs to a declared module.

## Remarks

The generation can still be a candidate. Reading its origin does not establish successful activation.

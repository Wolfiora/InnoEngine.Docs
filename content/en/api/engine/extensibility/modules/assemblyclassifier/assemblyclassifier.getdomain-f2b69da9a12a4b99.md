---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f2b69da9a12a4b99184edaa0e191caf81f04a9c58e615d9a63239c0c3779d308
symbol: engine:Inno.Extensibility.Modules:M:Inno.Extensibility.Modules.AssemblyClassifier.GetDomain(System.Reflection.Assembly)
title: AssemblyClassifier.GetDomain
kind: api
owners:
- Inno.Extensibility.Modules
apiSurface: source-clr
sourceFingerprint: d0b4a1c96ce14b3c37e4c7dfed9585c517e216e813ceec84c978e9234d855fa8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assembly`:** The assembly whose metadata should be inspected.

## Returns

The declared assembly domain.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `assembly` is `null`.

**Exception `T:System.InvalidOperationException`:** Thrown when the metadata is absent or invalid.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f5bf4718646d68ff391a308adc1db13bbe2c8cdaf9ac7f733edfa9b1c24545cb
symbol: engine:Inno.Extensibility.Modules:M:Inno.Extensibility.Modules.AssemblyClassifier.GetScope(System.Reflection.Assembly)
title: AssemblyClassifier.GetScope
kind: api
owners:
- Inno.Extensibility.Modules
apiSurface: source-clr
sourceFingerprint: 49f7bf3ec411116c33976e317ce30c46f5db672794c0c116d6c42829292b28de
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assembly`:** The assembly whose metadata should be inspected.

## Returns

The declared assembly scope.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `assembly` is `null`.

**Exception `T:System.InvalidOperationException`:** Thrown when the metadata is absent or invalid.

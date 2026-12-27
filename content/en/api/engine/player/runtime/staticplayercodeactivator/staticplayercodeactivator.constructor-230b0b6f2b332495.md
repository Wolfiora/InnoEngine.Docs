---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.230b0b6f2b3324952e3c8eef704b47f0c5b62d4a040289f65d4757b49d8d06b0
symbol: engine:Inno.Player.Runtime:M:Inno.Player.Runtime.StaticPlayerCodeActivator.#ctor(Inno.Runtime.GameCodeDeployment,System.Collections.Generic.IReadOnlyDictionary{System.String,System.Collections.Generic.IReadOnlyList{System.Reflection.Assembly}})
title: StaticPlayerCodeActivator.Constructor
kind: api
owners:
- Inno.Player.Runtime
apiSurface: source-clr
sourceFingerprint: 5e67a6670608d8a48d23fa686507033e51ecc2f711aabbaeb44b0ee9e1b21adf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deployment`:** The build-generated code identity closure.

**Parameter `assemblies`:** Explicit linked assembly instances grouped by logical code unit; values are copied.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** A linked assembly is absent, duplicated, or owned by an undeclared code unit.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d34ae691bee8a87ec4925e93592f766e8e253c6dd87fe33bdc20426a5a141001
symbol: engine:Inno.Runtime:M:Inno.Runtime.GameCodeUnit.#ctor(System.String,Inno.Extensibility.Modules.AssemblyDomain,System.Collections.Generic.IReadOnlyList{Inno.Runtime.GameCodeAssembly},System.Collections.Generic.IReadOnlyList{System.String})
title: GameCodeUnit.Constructor
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: a9867ed54148564d483122ffa065653899c0fb512caec45a27562d16d1d98b20
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The stable code unit identity.

**Parameter `domain`:** The ownership domain of this game's code.

**Parameter `assemblies`:** The exact ordered code identities to activate.

**Parameter `dependencies`:** The logical code units that precede this contribution.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The code unit identity, domain, code or dependencies are invalid.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.53bdd1afb0e528dfb75000327383cdc7a224fbcbfc6bff5fef86f2ee846c8333
symbol: engine:Inno.Runtime:M:Inno.Runtime.GameCodeDeployment.#ctor(System.Collections.Generic.IReadOnlyList{Inno.Runtime.GameCodeUnit})
title: GameCodeDeployment.Constructor
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 62369bcfc4a7d7119847e42e8162fb0f19ff3964364d2c6c50075fc51feee14d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `modules`:** Ordered immutable code unit contributions; an empty closure describes an engine-only composition.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** A code unit is null or duplicated, an assembly has multiple owners, or an upstream code unit is absent.

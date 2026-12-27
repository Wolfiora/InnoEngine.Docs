---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.93feafe33f105301df93eed2fcf028f6f744c52ad4c621de17f304757e2799d8
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeModuleDescriptor.#ctor(Inno.Runtime.Contracts.RuntimeModuleID,System.Int32,System.Collections.Generic.IReadOnlyList{Inno.Runtime.Contracts.RuntimeModuleID},Inno.Runtime.Contracts.RuntimeModuleRequirement)
title: RuntimeModuleDescriptor.Constructor
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: fa40c87dda2e7e2808365f4318588eaedd6886117426672b646c7e72fe92d2e4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The session declaration ID.

**Parameter `order`:** The deterministic tie-break order among otherwise independent modules.

**Parameter `dependencies`:** Features that must attach and execute before this module.

**Parameter `requirement`:** Whether startup must succeed or may remain explicitly unavailable after complete compensation.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `id` is invalid or a dependency is invalid, duplicated, or self-referential.

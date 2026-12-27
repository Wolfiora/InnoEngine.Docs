---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0be9638c4b5d0e4d43f7e7612ac0c29184c240ac4c0b41ecd6e2b75f5e660abd
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobScheduler.CombineDependencies(System.ReadOnlySpan{Inno.Core.Jobs.JobHandle})
title: JobScheduler.CombineDependencies
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: d45f0e8f1a4102363e2480eca419776787faecd1ad9afb1e5f3ba42200f70823
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `dependencies`:** Handles combined by the returned synchronization point.

## Returns

A generation-safe combined handle.

## Exceptions

**Exception `T:System.ArgumentException`:** A supplied handle is uninitialized.

**Exception `T:System.InvalidOperationException`:** A supplied handle belongs to another scheduler or a retired frame.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3b8e05ca914dadea2fd24e3dfe7b2af06f9ffbcc0320a4b679a9b6da0f42d4d3
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobScheduler.Schedule(System.Action{System.Object},System.Object,System.ReadOnlySpan{Inno.Core.Jobs.JobHandle})
title: JobScheduler.Schedule
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 1977efe46fdf113f5cd1c54da2b4b23c2e902040da12fe1b49671409211a2faf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `job`:** The operation receiving `state`.

**Parameter `state`:** Optional caller-owned state passed to the operation.

**Parameter `dependencies`:** Handles that must complete before the operation becomes runnable.

## Returns

A generation-safe handle representing the scheduled operation.

## Exceptions

**Exception `T:System.ArgumentException`:** A supplied handle is uninitialized.

**Exception `T:System.InvalidOperationException`:** A supplied handle belongs to another scheduler or a retired frame.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.595b76d1abbb19a4a10cfede796f01666c3fbbc7509f9a75d5da88bcbf91d66e
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.BuildCachePublisher.RetireExitedLoaders(System.Threading.CancellationToken)
title: BuildCachePublisher.RetireExitedLoaders
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: c269990d95879e829a265faef8833aeeb2f63b67061824995ea4647c76f44b80
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cancellationToken`:** Cancels before another directory is removed.

## Exceptions

**Exception `T:System.InvalidOperationException`:** This publisher does not manage private process directories.

**Exception `T:System.IO.InvalidDataException`:** An ownership record does not identify its exact directory and lease.

## Remarks

Only for terminal process directories that no other artifact depends on. A loader may retain shared dependencies, but this operation never follows them. A busy publisher defers the batch.

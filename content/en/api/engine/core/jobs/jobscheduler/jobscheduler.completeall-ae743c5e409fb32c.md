---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ae743c5e409fb32cb870d61a202d98c0beaa7969080bf10677eda4f4a29ee1a0
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobScheduler.CompleteAll(System.ReadOnlySpan{Inno.Core.Jobs.JobHandle})
title: JobScheduler.CompleteAll
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 89cf7ca906727fe799ba6047f1e65bb01ddc9a9420cb2a03e33bbd73892b9bca
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handles`:** The generation-safe operation handles to complete.

## Exceptions

**Exception `T:System.ArgumentException`:** A supplied handle is uninitialized.

**Exception `T:System.InvalidOperationException`:** A supplied handle belongs to another scheduler or a retired frame.

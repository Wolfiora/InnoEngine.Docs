---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5273c72c4ca7890cb888189a8e23c008af3dfe1f431c191af2e213c8ee833cb4
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobScheduler.Complete(Inno.Core.Jobs.JobHandle)
title: JobScheduler.Complete
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: fc8169254e0a273bfc2df486737f3762695b406f235fbb72d0803b9b1c7f8e40
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** The generation-safe operation handle to complete.

## Exceptions

**Exception `T:System.ArgumentException`:** A supplied handle is uninitialized.

**Exception `T:System.InvalidOperationException`:** A supplied handle belongs to another scheduler or a retired frame.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e8ef124ad4f86fdf4500a1745322e12ee7312e1760b228df63eed7bbd4f3d80
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.ProcessOwnedDirectory.RetireForCurrentProcessAsync(System.String,System.Threading.CancellationToken)
title: ProcessOwnedDirectory.RetireForCurrentProcessAsync
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 8bb69f29b6ffce2980f6bcc2c01cb476fd5df4896b6b747afc920d5bb83309f7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `directory`:** The absolute directory returned by `M:Inno.Core.IO.ProcessOwnedDirectory.CreateForProcessAsync(System.String,System.String,System.Threading.CancellationToken)`.

**Parameter `cancellationToken`:** Cancels while waiting for ownership. Once deletion starts it runs to completion.

## Returns

Completion after payload and claim removal.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The directory is unclaimed or was created by a different process.

**Exception `T:System.IO.IOException`:** A consumer remains active, cannot be verified, or deletion fails.

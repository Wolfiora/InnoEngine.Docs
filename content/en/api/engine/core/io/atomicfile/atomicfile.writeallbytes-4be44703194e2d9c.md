---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4be44703194e2d9ca432261d23c7d730adaac374fb16ed6ecad5619c5e86a06f
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.AtomicFile.WriteAllBytes(System.String,System.ReadOnlySpan{System.Byte},System.Boolean,System.Threading.CancellationToken)
title: AtomicFile.WriteAllBytes
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 507c558d080cabd7857480c99b89a1781079db914d966e394bb25ce99d40277e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** The destination path.

**Parameter `data`:** The complete file payload.

**Parameter `overwrite`:** Whether an existing destination may be replaced.

**Parameter `cancellationToken`:** Cancellation checked before staging and at the publication boundary. Cancellation after publication does not undo it.

## Exceptions

**Exception `T:System.ArgumentException`:** The destination path is invalid or does not lexically name a file.

**Exception `T:System.IO.IOException`:** Staging, publication, or cleanup fails, including when the destination is an existing directory.

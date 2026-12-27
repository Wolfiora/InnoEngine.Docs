---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4be44703194e2d9ca432261d23c7d730adaac374fb16ed6ecad5619c5e86a06f
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.AtomicFile.WriteAllBytes(System.String,System.ReadOnlySpan{System.Byte},System.Boolean,System.Threading.CancellationToken)
title: AtomicFile.WriteAllBytes
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: f000d58d355433e7832491c37f501de7a39bc918a83056f997b3e2f4668ca58c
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

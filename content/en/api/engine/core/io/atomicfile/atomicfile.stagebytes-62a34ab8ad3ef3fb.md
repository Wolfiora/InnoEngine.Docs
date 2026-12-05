---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.62a34ab8ad3ef3fbf8877c39b296f7f888ef8d5fe09e93bd0d83c80d229967fd
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.AtomicFile.StageBytes(System.String,System.ReadOnlySpan{System.Byte},System.Boolean,System.Threading.CancellationToken)
title: AtomicFile.StageBytes
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 4cb3111eda9ab7c022eeafdda58464656d14b427e87324de0e625142e2530664
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** The destination path.

**Parameter `data`:** The complete file payload.

**Parameter `overwrite`:** Whether publication may replace an existing destination.

**Parameter `cancellationToken`:** Cancellation checked before allocating filesystem resources.

## Returns

An owned candidate that the caller must dispose, even if it is not committed.

## Exceptions

**Exception `T:System.OperationCanceledException`:** Cancellation was requested before staging.

**Exception `T:System.IO.IOException`:** The destination is an existing directory or the complete candidate could not be staged.

**Exception `T:System.ArgumentException`:** The destination path is invalid or does not lexically name a file.

## Remarks

The caller must control the candidate's parent directory until disposal.

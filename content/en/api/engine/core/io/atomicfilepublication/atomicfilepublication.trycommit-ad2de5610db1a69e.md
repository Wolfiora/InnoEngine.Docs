---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ad2de5610db1a69e02a7a0185db77b87e18d583f77f3cd5e52202c5432c11986
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.AtomicFilePublication.TryCommit(System.Threading.CancellationToken)
title: AtomicFilePublication.TryCommit
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 1d7232a9e6259b5f221b7c283ff4d74d143a52c847a7d3439d9e686e2c775414
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cancellationToken`:** Cancellation before the installation attempt preserves the destination. Cancellation afterward cannot undo it.

## Returns

True when installation succeeds; false when cancellation wins. Actual filesystem failures throw.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** The owned candidate was already retired.

**Exception `T:System.InvalidOperationException`:** A commit decision was already made for this candidate.

**Exception `T:System.IO.IOException`:** Installation failed, or create-only installation succeeded but the filesystem could not retire the candidate.

**Exception `T:System.PlatformNotSupportedException`:** The host cannot atomically install a file without replacing an existing file.

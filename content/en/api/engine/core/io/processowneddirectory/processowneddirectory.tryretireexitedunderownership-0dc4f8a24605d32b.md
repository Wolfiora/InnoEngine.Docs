---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0dc4f8a24605d32bd8eecc271e2a2d68ec8dacaf1039dc97385f22b85e232ff9
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.ProcessOwnedDirectory.TryRetireExitedUnderOwnership(System.String,System.String,System.Threading.CancellationToken)
title: ProcessOwnedDirectory.TryRetireExitedUnderOwnership
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 948d84ecc5eeda3c3421b6cb5a573217e9f37d3dbdad0978acb25ccd7e62a372
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `root`:** The absolute producer root whose owner.lock the caller owns.

**Parameter `record`:** A claim in this root. Its identity must match its recorded child.

**Parameter `cancellationToken`:** Cancels before removal starts.

## Returns

True after removing the claim. A live or unverifiable owner retains the directory.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The claim does not match its location.

**Exception `T:System.TimeoutException`:** A reader still holds the child lease.

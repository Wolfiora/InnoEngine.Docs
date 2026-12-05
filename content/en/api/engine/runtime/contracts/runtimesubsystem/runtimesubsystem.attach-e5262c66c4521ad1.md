---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e5262c66c4521ad144d4a69aa864718dc57f58058416cfd1448fc265db4cc338
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeSubsystem.Attach(Inno.Runtime.Contracts.RuntimeSubsystemContext)
title: RuntimeSubsystem.Attach
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 877b81b89c784a19e9776846a912b5f9a582c1bc391f916f695d2f962be2ef08
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The pipeline owner, or null for a directly driven standalone domain runtime.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The subsystem is already started.

## Remarks

The caller must own this instance before attachment. Failed attachment stops admission but leaves partial resources with that owner, which must drive Dispose through any pending retirement.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.755e241614d49c133451b7fa9fdb8349631fafdebe8367ae83e8074e969028c6
symbol: scripting:Inno.Runtime.Contracts:M:InnoEngine.Runtime.RuntimeSubsystem.Attach(InnoEngine.Runtime.RuntimeSubsystemContext)
title: RuntimeSubsystem.Attach
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: editor-script
sourceFingerprint: 037bd2295f21a410433ffaafbeeb64b20b7e5a65ee488d931615378e5d1a2b57
apiScope: Runtime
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

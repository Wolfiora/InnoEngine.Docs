---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.25135fb224db71a387dfc9ea8682f6669aa21adcedb366924bd6a0fb964d2a2b
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.DedicatedThreadLease.Join(System.TimeSpan)
title: DedicatedThreadLease.Join
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 284f41ac3d4011503074c8d9056e93a221885af3fa57c1a170bdbc40e4cb56dd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `timeout`:** The maximum join interval.

## Returns

True after exit, or false while the thread still owns its claim.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The worker attempted to join itself.

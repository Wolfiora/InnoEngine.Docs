---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7b190bcc4406256711256d198d83ccd5d57befbf7d282dba701ba21270bf9442
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.IDedicatedThreadLease.Join(System.TimeSpan)
title: IDedicatedThreadLease.Join
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: f7e71701d8462c889c954ffeb12b366eb34d74f13da5c86a9a1a97acb28e9797
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `timeout`:** The join interval, including an infinite wait for mandatory drains.

## Returns

True after termination or false if the claim is still held.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The worker attempted to join itself.

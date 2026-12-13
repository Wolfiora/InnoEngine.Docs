---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.faa2b7644f64604017b6dce1c5d7f519cd4f42f1f579a79618d562e02fcdaf1e
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.Tick(System.Single)
title: RuntimeSession.Tick
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 605fd2d4148e4caf799e098bfa3b298b1b87d828067c713e95ed1f7d377e5bc8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deltaTime`:** The elapsed frame time in seconds; negative values are treated as zero.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** Thrown when this session has been disposed.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** A faulted generation still owns live dependencies and cannot execute another frame.

**Exception `T:System.InvalidOperationException`:** Scene preparation still owns this session.

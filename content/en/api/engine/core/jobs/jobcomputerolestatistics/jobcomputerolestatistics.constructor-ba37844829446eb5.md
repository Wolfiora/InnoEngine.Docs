---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ba37844829446eb5481428bc6dbef4e1e64c2d98b3c3816a712143094e8e662b
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobComputeRoleStatistics.#ctor(System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.Int64,System.String)
title: JobComputeRoleStatistics.Constructor
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 59f919b87b3c09ee3118eec6469e04bcbd2d2c11ff8db2866807eef2956731f5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `role`:** The lane or protocol role name.

**Parameter `capacity`:** The largest grant available to this role under the current policy.

**Parameter `inUse`:** The number of units already charged to this role.

**Parameter `peak`:** The largest number of units charged concurrently since process startup.

**Parameter `queued`:** The number of requests awaiting dispatch.

**Parameter `rejected`:** The cumulative number of requests denied by admission limits.

**Parameter `waitReason`:** The current dispatch constraint, or an empty string when no work is queued.

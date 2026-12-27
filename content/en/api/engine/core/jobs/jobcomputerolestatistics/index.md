---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9ddec6342059214a07c83a7fe2e394b59c68544f3244a582998abc7c96bdb0a1
symbol: engine:Inno.Core.Jobs:T:Inno.Core.Jobs.JobComputeRoleStatistics
title: JobComputeRoleStatistics
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 34b3bf45b887d48028e7d1c82c8b991a4f074daa207bc975081097b8f7fd1161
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

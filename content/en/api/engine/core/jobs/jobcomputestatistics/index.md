---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.38e7cd28a1f331e3d61bfdc6158b4075d748d21605a2063fa32e47ad49123c56
symbol: engine:Inno.Core.Jobs:T:Inno.Core.Jobs.JobComputeStatistics
title: JobComputeStatistics
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 318e1762b4b6f45067e059a459f0acd7b45fa3d95bf25b88dd37a3412995f309
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `capacity`:** The current allowance. A reduction drains existing grants before admitting more work.

**Parameter `inUse`:** The total units currently granted.

**Parameter `peak`:** The largest simultaneous grant total since process startup.

**Parameter `queued`:** The number of ready frame jobs and waiting compute requests.

**Parameter `rejected`:** The cumulative number of operations refused at admission.

**Parameter `isPlaying`:** Whether admission reserves room for frame execution when multiple units are available.

**Parameter `roles`:** The contribution of each role, including previously active child roles.

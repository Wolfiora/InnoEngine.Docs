---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fad8358f200a62b26c05b26aa52dfa0b957053b6076e6dc1e48447ee6d2c05cb
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobComputeStatistics.#ctor(System.Int32,System.Int32,System.Int32,System.Int32,System.Int64,System.Boolean,System.Collections.Generic.IReadOnlyList{Inno.Core.Jobs.JobComputeRoleStatistics})
title: JobComputeStatistics.Constructor
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 06ef6e7a7e055027e396dbd508d84ea9775c8b33dae7815fa93311386b66b1f9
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

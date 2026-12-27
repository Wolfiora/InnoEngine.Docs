---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dc04314404fa66532db9dcb1704a99f83608c670f634ebcb17913935aeed6809
symbol: engine:Inno.Scripting.Reload:T:Inno.Scripting.Reload.ScriptWorkerBudgetStatistics
title: ScriptWorkerBudgetStatistics
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 5bfc9e91ab1690da5374efbc6b429c852e021385c648318308fcd81a7a604d6f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `capacity`:** The project limit across both roles, including the shared replacement.

**Parameter `inUse`:** The number of granted slots, including workers awaiting confirmed exit.

**Parameter `peak`:** The highest simultaneous slot use since the budget was created.

**Parameter `queued`:** The number of requests waiting for role or shared replacement capacity.

**Parameter `rejected`:** The cumulative number of reservations canceled or timed out before admission.

**Parameter `authoring`:** The Authoring role at the same instant.

**Parameter `execution`:** The Execution role at the same instant.

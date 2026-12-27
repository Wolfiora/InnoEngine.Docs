---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.99f484faf7faa3a18fdbc54f32975e1176f30b205bbc098c77182c5dc3cd71e8
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptWorkerBudgetStatistics.#ctor(System.Int32,System.Int32,System.Int32,System.Int32,System.Int64,Inno.Scripting.Reload.ScriptWorkerRoleStatistics,Inno.Scripting.Reload.ScriptWorkerRoleStatistics)
title: ScriptWorkerBudgetStatistics.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 78d09229f0989f5d56c8ad2f13a883ad0ada0db965dc50e7dca21acaccf62a93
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

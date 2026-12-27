---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.57d3ff03301183557ef26ce4c9e74ebb659e8e8208520c1882d3cd331b5380e7
symbol: engine:Inno.Scripting.Reload:T:Inno.Scripting.Reload.ScriptWorkerRoleStatistics
title: ScriptWorkerRoleStatistics
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 22340c34c23fd095f7451591ff9de7c0405903c499d8b3f9c68bdb708a4d3212
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `role`:** The name of the role that requested these worker slots.

**Parameter `capacity`:** The per-role slot limit, subject to the shared project limit.

**Parameter `inUse`:** The number of granted slots, including workers awaiting confirmed exit.

**Parameter `peak`:** The highest simultaneous slot use since the budget was created.

**Parameter `queued`:** The number of requests waiting for role or shared replacement capacity.

**Parameter `rejected`:** The cumulative number of reservations canceled or timed out before admission.

**Parameter `waitReason`:** The capacity constraint on the next request, or an empty string when the queue is empty.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.60d8b74f2ab722db3b69d096fdfbf3ca3fccc1e1424813c6fcfb25b88f11e370
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptWorkerRoleStatistics.#ctor(System.String,System.Int32,System.Int32,System.Int32,System.Int32,System.Int64,System.String)
title: ScriptWorkerRoleStatistics.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 59402cc51bdb4ce9e07481fe3ce5550a8f03fcf6ada97d6c5456364628378246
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

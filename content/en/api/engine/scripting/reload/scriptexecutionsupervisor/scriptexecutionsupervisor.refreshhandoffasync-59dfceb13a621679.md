---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.59dfceb13a621679087443eb3fd8bcc982fcb48e746a825f0c78f35639fc1efa
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.RefreshHandoffAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Reload.ScriptExecutionCheckpoint,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.RefreshHandoffAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 387d6f072d1ed907ccf82ed4243229f6bf315bbb07fe53f731e3f587e3951672
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `candidate`:** The exact unpublished generation staged by this supervisor.

**Parameter `checkpoint`:** A checkpoint issued by the current active worker for the candidate's project session.

**Parameter `cancellationToken`:** Cancels the exchange and retires the candidate if restoration already began.

## Returns

True after the candidate has restored the checkpoint. A busy supervisor or mismatched identity returns false.

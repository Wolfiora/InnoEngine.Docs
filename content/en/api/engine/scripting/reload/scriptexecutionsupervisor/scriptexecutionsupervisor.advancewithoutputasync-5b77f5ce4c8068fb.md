---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5b77f5ce4c8068fbcf26d0104dce88c96a17fdabbd5195b60c1561456fa7b37a
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.AdvanceWithOutputAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Single,System.ValueTuple{System.Int32,System.Int32},System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.AdvanceWithOutputAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 20cf1452f08d91b6f22e41f980dcbcf42db6c06c94f87bdc54fb838fa5f57876
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The exact published generation expected by the caller.

**Parameter `deltaTime`:** The non-negative finite elapsed time in seconds.

**Parameter `size`:** Requested Game View dimensions in pixels within the detached image budget.

**Parameter `input`:** The detached input snapshot, valid until the frame exchange completes.

**Parameter `cancellationToken`:** Cancels the frame and revokes the generation on a failed exchange.

## Returns

Whether the frame was admitted, and a detached image if one is ready. The receiving owner must recheck authority when presenting the image.

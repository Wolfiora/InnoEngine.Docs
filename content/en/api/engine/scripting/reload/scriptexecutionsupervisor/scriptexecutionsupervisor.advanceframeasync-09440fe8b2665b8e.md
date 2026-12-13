---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.09440fe8b2665b8ed4fbe15586408e4ab447c5c4765172976f1cabdf80aa1c5e
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.AdvanceFrameAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.Single,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.AdvanceFrameAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: a32741607bae47dda333f7755e9f94ed06052459d8a4071ea98ea9056ba0f9cc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The exact published generation expected by the caller.

**Parameter `deltaTime`:** The non-negative finite elapsed time in seconds.

**Parameter `input`:** The detached input snapshot, valid until the frame exchange completes.

**Parameter `cancellationToken`:** Cancels the frame. A failed exchange revokes the worker's authority and begins retirement.

## Returns

True once the frame completes, or false when the generation is unavailable or already advancing a frame.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.96c63eb6b38c87cdc6173baf88c7cd44bf3b76403dfdcb80cf31a20940f31625
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.StageHandoffAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.IDisposable,System.Func{Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken,System.Threading.Tasks.Task},Inno.Scripting.Reload.ScriptExecutionCheckpoint,System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.StageHandoffAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: b41f290e7ea812adee2c0b5fb9af4c49b363f5ba9be5bfaddfbd3f9eef2fb87a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The candidate's exact product, project session and generation.

**Parameter `artifactLease`:** The artifact lease transferred on invocation, including when the checkpoint is declined.

**Parameter `prepare`:** Sends and validates the candidate's frozen artifact inputs before checkpoint restoration.

**Parameter `checkpoint`:** A checkpoint issued by this supervisor for the same project session.

**Parameter `cancellationToken`:** Cancels preparation and triggers candidate retirement.

## Returns

True if the candidate restored the checkpoint. Publication also requires the source frame to remain current.

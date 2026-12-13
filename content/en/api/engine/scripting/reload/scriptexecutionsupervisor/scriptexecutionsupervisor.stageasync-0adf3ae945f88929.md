---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0adf3ae945f889294cc42ab563978cb3cfd4f5b185126e6f0284f40a24dec4da
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.StageAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,System.IDisposable,System.Func{Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken,System.Threading.Tasks.Task},System.Threading.CancellationToken)
title: ScriptExecutionSupervisor.StageAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: ea278aeb7c027bdab66de7c64581cc9bbcb62fd62027ac16fe5971a7f8cd6004
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The candidate's exact product, project session and generation.

**Parameter `artifactLease`:** An owned artifact lease transferred on invocation, including on cancellation or rejection.

**Parameter `prepare`:** Sends and validates the candidate's frozen inputs through its authenticated connection. Preparation must observe cancellation before returning its artifact lease to this owner.

**Parameter `cancellationToken`:** Cancels preparation and triggers candidate retirement.

## Returns

True when this candidate was prepared, or false when the slot is occupied or the generation is stale.

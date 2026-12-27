---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c43ccdcf1c416fb84561189ca53eca1425d0fcd966770cb36cebd47e6fdc41c6
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionHandshake.AcceptAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Guid,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionHandshake.AcceptAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: f8d08b8febf29a19ecd933abb9fc287b2b23e10b468018c3e63c815cf5af34a0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The private connection inherited from the Editor that launched this worker.

**Parameter `productBuildID`:** The build identity read from this worker's shipped Editor entry.

**Parameter `secret`:** The launch secret provided to this worker outside the framed connection.

**Parameter `cancellationToken`:** Cancels the handshake before the worker accepts any execution messages.

## Returns

The authenticated execution generation.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6b3da2991e24999eb628c885c4d2fd0eb2eeb64c9dccb7a90433dec5ecd9c8e6
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.InspectObjectAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Guid,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.InspectObjectAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: fc6819430840367e22b4f7cdd824e1830dc1425ffa7e3e292c04792ee3d12465
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The published worker's connection.

**Parameter `target`:** Persistent identity in the worker scene.

**Parameter `changes`:** A single bounded property payload, or empty to read.

**Parameter `cancellationToken`:** Cancels the connection on an interrupted exchange.

## Returns

Detached snapshots on read, empty memory on successful write, or null for a rejection.

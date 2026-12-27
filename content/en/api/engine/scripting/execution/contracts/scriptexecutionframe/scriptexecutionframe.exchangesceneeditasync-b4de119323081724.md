---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b4de119323081724cf33a4e55a99b743a7eeb74d144dc24ec080a0220a092460
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ExchangeSceneEditAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.ReadOnlyMemory{System.Byte},Inno.Scripting.Execution.ScriptExecutionControl,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ExchangeSceneEditAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 89e33f2eec29ccdee82c8d7111b6f0b1a85fd64165f483558fc140ab49dfaca7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The published generation's authenticated connection.

**Parameter `payload`:** The bounded request encoded by the scene owner.

**Parameter `control`:** The ordered operation state of the connection.

**Parameter `cancellationToken`:** Cancels the exchange; an interrupted exchange does not establish whether the edit ran.

## Returns

The detached receipt and whether execution of this exchange changed the world.

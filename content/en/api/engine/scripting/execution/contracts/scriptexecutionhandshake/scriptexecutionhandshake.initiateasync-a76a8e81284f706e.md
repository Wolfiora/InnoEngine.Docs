---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a76a8e81284f706e2031f62ba0b1f276e9eb7e386a81d8592d651badd89de4f5
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionHandshake.InitiateAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionHandshake.InitiateAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 9d968bdc17acc43a9463e93d6e551ffd165c93741d80ad8f48ce725a2045e5ae
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The private connection before any execution messages have been exchanged.

**Parameter `identity`:** The nonempty product and project session identity and positive generation.

**Parameter `secret`:** A fresh 32-byte cryptographic secret shared only with this launched worker.

**Parameter `cancellationToken`:** Cancels the handshake before the connection enters service.

## Returns

A task that completes after the expected worker proof has been verified.

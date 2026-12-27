---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3088e63f8b61c7e6425c5f34c12197d1eff31595411a0a1d7e6d0e72518cedf3
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadJsonAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadJsonAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: bb436c8bf3794cdb4d5c8bd7418eb67164d36c713d4e344c1177badf0c8776c7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** Authenticated worker channel.

**Parameter `request`:** Encoded page or property request from the session owner.

**Parameter `cancellationToken`:** Cancels the frame exchange.

## Returns

Detached JSON, or null for an unavailable result.

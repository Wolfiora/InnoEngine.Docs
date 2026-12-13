---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6dc12ad0644f94ea8cec298bd41a2227dcab1cf64082c1494a2d8b2f9621ed6c
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadPropertyAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadPropertyAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 4fa9b93f08bffc4d0927bf9bb98b1e51e9a14a4c7277ab6d06964b43b5dc24af
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** Authenticated worker channel.

**Parameter `request`:** Encoded property request from the session owner.

**Parameter `cancellationToken`:** Cancels the frame exchange.

## Returns

Detached JSON, or null for an unavailable property.

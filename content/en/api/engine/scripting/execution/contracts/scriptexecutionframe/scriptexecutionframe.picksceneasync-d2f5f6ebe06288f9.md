---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d2f5f6ebe06288f9f7fc2f0ed037af524712b94577bb712e51d80be6ecfb0768
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.PickSceneAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.PickSceneAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 5bcf031d096365a65cae99f9f7b373772ef6127bdbd4b962dcb18496314c4d8a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The generation-bound connection.

**Parameter `request`:** An encoded pick request.

**Parameter `cancellationToken`:** Cancels the exchange.

## Returns

An exact target, an empty target for a miss, or null for an unavailable frame.

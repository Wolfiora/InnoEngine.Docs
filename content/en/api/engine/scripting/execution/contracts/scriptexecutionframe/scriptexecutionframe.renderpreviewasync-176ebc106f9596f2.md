---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.176ebc106f9596f208d99521f1ee17b510374baec29cb3f25886b231bc38dc04
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.RenderPreviewAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,System.ValueTuple{System.Int32,System.Int32},System.Threading.CancellationToken)
title: ScriptExecutionFrame.RenderPreviewAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 2d9abe372ed14a0c18a8b3ec308e17fd49b087695d7295d0c47e08086f30d6fa
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection after addressing a preview.

**Parameter `identity`:** The active execution generation.

**Parameter `size`:** Requested physical output dimensions.

**Parameter `cancellationToken`:** Cancels this exchange and invalidates the connection.

## Returns

A fresh image or null when this world cannot produce output.

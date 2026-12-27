---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d9fa59bc4828cc99e3c8563191db3156f0fb7ae572abc7bff2577f454e0f54b6
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.ExchangeSceneEditAsync(Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionSceneEdit,System.Threading.CancellationToken)
title: ScriptExecutionSession.ExchangeSceneEditAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 68e5839f512ece59ad7338a4901257888811885af44e64da461999cfb0d8334f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The generation observed when the operation was prepared.

**Parameter `request`:** The bounded scene request, including its request identity.

**Parameter `cancellationToken`:** Cancels the admission wait. Once admitted the exchange drains even if the caller cancels.

## Returns

The authoritative detached receipt, or an unknown outcome after interrupted delivery.

## Remarks

Only one hierarchy or edit exchange is queued at a time. New mutations are refused during handoff.

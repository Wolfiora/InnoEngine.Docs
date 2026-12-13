---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9fbb13c7891fb516e84b63f647cdcca36b3d68f4e91ab5537534569e1775f324
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyToInspectionAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Nullable{System.ReadOnlyMemory{System.Byte}},System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyToInspectionAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 6b7925cf67ae05236247af1d8a0ce843403ec38070dfc826f4dd8308762b7e27
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The worker connection that received the request.

**Parameter `result`:** Property bytes for a read, empty memory for a committed write, or null for rejection.

**Parameter `cancellationToken`:** Cancels the response.

## Returns

Completion after writing the receipt and any requested property data.

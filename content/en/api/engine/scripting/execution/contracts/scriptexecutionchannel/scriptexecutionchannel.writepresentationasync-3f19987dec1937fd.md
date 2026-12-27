---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3f19987dec1937fdcfe298f210337e6808cad2ad5f4ecd0391a792cdcbf80b76
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionChannel.WritePresentationAsync(System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionChannel.WritePresentationAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 836f868b5c24c8924ae38d0172cd0e4d2f5b54a8b227328c165c5db7625d445c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payload`:** The bounded platform metadata. It does not include pixels.

**Parameter `cancellationToken`:** Cancels the pending write and invalidates the channel on interruption.

## Returns

The completion of the offer write.

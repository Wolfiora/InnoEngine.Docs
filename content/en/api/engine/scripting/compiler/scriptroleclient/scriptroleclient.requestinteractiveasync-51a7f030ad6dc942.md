---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51a7f030ad6dc94261d97f1d58c2e387bcf6b65fcf3853fb66d27c729a562e80
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRoleClient.RequestInteractiveAsync(System.Int64,System.Byte[],System.Func{System.Byte[],System.Byte[]},System.Threading.CancellationToken)
title: ScriptRoleClient.RequestInteractiveAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: c52c779c7f177a3e67c3190ae56f4010d55aa59f3ef87c24184e0fd195bbafd5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `revision`:** The generation that owns the operation and every continuation.

**Parameter `payload`:** Initial request bytes.

**Parameter `answer`:** Supplies a continuation for an input request or null when the worker has finished.

**Parameter `cancellationToken`:** Cancels the entire operation and retires its connection.

## Returns

The final reply from the original worker.

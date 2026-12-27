---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9447259f18ab613dfc3482becae6f6614f01561db0f2739fba53e3a4337018fc
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRoleClient.RequestAsync(System.Int64,System.Byte[],System.Threading.CancellationToken)
title: ScriptRoleClient.RequestAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 8c6aee0c253728868c1b05b4fa5042bc4de970c1746d773934316a100263ad7d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `revision`:** A positive, nondecreasing project revision.

**Parameter `payload`:** Up to 64 MiB of immutable request bytes.

**Parameter `cancellationToken`:** Cancels the exchange and retires the connection.

## Returns

The authenticated reply bytes.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Another exchange is active or the revision is stale.

**Exception `T:System.IO.InvalidDataException`:** A frame exceeded its limits or did not authenticate.

**Exception `T:System.OperationCanceledException`:** The exchange was canceled or exceeded its three-minute budget.

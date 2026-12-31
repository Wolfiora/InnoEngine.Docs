---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c4aec8be3b77496d6d137b1ea533788dfb5a63e6d5c9d8166b522072ab7f75d4
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadDocumentInputAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Guid,System.String,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadDocumentInputAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 9b0da1b874d14d6ab7e8a41b4371310abb063e126095dd3b82b65a5310b454f5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The current worker connection.

**Parameter `id`:** Persistent identity, or empty for a path lookup.

**Parameter `path`:** Canonical source path, or empty for an identity lookup.

**Parameter `cancellationToken`:** Cancels the entire exchange.

## Returns

Detached bytes, or empty when the snapshot contains no matching input.

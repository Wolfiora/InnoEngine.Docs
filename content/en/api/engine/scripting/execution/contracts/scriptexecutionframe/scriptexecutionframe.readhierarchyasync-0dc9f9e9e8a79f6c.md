---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0dc9f9e9e8a79f6ca5d3262b22658cdb895db4b7a402b916a2b5ed202110a9e8
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadHierarchyAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionHierarchy,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadHierarchyAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: d012ebc3a255f63b62a2139dd3ee4fcd53c9ae1c578bba14ffb082904f946088
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The published worker connection.

**Parameter `identity`:** The exact worker generation expected in the reply.

**Parameter `baseline`:** The last accepted baseline for this generation, or null to request a complete hierarchy.

**Parameter `cancellationToken`:** Cancels the exchange.

## Returns

The current immutable hierarchy, or null when the owner cannot publish one within its budget.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6e9537a30a446a14de64d3aec09b1f64c5ec12fac573aee69581b6d7d277fe3a
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadSceneInspectionAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionSceneTarget,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadSceneInspectionAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: d3203f8ff271eb2ed1132db7ebb19dcfbc65462fa7730c8b7cbd0137b43c9144
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The published worker connection.

**Parameter `identity`:** The exact published generation.

**Parameter `target`:** The exact scene object to inspect.

**Parameter `cancellationToken`:** Cancels the exchange.

## Returns

The detached inspection, or null when unavailable.

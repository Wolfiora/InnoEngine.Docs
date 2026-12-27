---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3a291ca65bf5282c55eadb3850171d68ade8c2a5beaead42081f47a3be89aaee
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.OpenPreviewAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Guid,Inno.Scripting.Execution.ScriptExecutionPreviewStart,System.Threading.CancellationToken)
title: ScriptExecutionFrame.OpenPreviewAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 1d3d580a9422872774a70f87c08694fdf79854da438340ddbc8aabe2ff39c26c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The published worker connection.

**Parameter `previewID`:** Unique identity within this generation.

**Parameter `start`:** A detached initial scene, optional seed and initializer.

**Parameter `cancellationToken`:** Cancels the exchange.

## Returns

The initial state, or null when the worker rejected the preview.

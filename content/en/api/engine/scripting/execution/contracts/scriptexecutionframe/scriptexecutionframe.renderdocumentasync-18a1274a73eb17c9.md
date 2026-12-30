---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.18a1274a73eb17c934604d9efd6315f1364e4968ef32df2e69d7ec4a6e1a34c6
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.RenderDocumentAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionDocument,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionFrame.RenderDocumentAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 4713ade726da028130b76839473729794d024832c16d5e521a8437cef166af25
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** Authenticated connection to the active preview worker.

**Parameter `identity`:** Identity of the currently published generation.

**Parameter `document`:** Detached view parameters, scene sources and output dimensions.

**Parameter `journal`:** Ordered document transfers for this worker generation. Keep acknowledged scene buffers immutable.

**Parameter `cancellationToken`:** Cancels the entire exchange and invalidates the connection.

## Returns

Metadata and pixels from the same worker submission.

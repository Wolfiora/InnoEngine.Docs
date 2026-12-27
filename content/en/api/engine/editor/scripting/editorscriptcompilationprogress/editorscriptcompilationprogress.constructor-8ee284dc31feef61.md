---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8ee284dc31feef61ea1b0a33b270967cd03000f733d03532708fcb522c1f7905
symbol: engine:Inno.Editor.Scripting:M:Inno.Editor.Scripting.EditorScriptCompilationProgress.#ctor(System.Int64,System.Single,System.String,System.Boolean,System.Boolean,System.Boolean)
title: EditorScriptCompilationProgress.Constructor
kind: api
owners:
- Inno.Editor.Scripting
apiSurface: source-clr
sourceFingerprint: 8fe9dfabc0c775e24fa68a566fd77a123c6d3f686ddb982444f1f82016e9a554
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operationID`:** The request identity within the owning script host.

**Parameter `fraction`:** The completed fraction of the complete reload workflow.

**Parameter `status`:** The current stage or failure diagnostic.

**Parameter `cancellationRequested`:** Whether cancellation is draining owned work.

**Parameter `canCancel`:** Whether this exact operation currently admits cancellation.

**Parameter `isApplying`:** Whether the host is preparing or publishing a replacement generation.

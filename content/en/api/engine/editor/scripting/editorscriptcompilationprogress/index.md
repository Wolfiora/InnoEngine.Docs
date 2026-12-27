---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.scripting.1f76146da52f7886
symbol: engine:Inno.Editor.Scripting:T:Inno.Editor.Scripting.EditorScriptCompilationProgress
title: EditorScriptCompilationProgress
kind: api
owners:
- Inno.Editor.Scripting
apiSurface: source-clr
sourceFingerprint: 54d369263ab9c966d0c0479ac024dfbbb53f454cf9bd60da7e27fca789c4711b
contracts:
- project.inno-editor-scripting

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Parameters

**Parameter `operationID`:** The request identity within the owning script host.

**Parameter `fraction`:** The completed fraction of the complete reload workflow.

**Parameter `status`:** The current stage or failure diagnostic.

**Parameter `cancellationRequested`:** Whether cancellation is draining owned work.

**Parameter `canCancel`:** Whether this exact operation currently admits cancellation.

**Parameter `isApplying`:** Whether the host is preparing or publishing a replacement generation.

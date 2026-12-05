---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3a472a88cf2c71a9c10bd91a48b03862f5ddc893f57a22d0534a08a2ecb21c17
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionResult.Failure(InnoEditor.Interactions.EditorActionStatus,System.String,InnoEngine.Diagnostics.Diagnostic)
title: EditorActionResult.Failure
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 405aba1f3c79c0c5471264164546ae0a02b63111fe6db4a45a90d06a934a3624
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `status`:** A status other than success or running.

**Parameter `message`:** The user-facing explanation.

**Parameter `diagnostic`:** Optional neutral detail shared with Diagnostics.

## Returns

An immutable failure result.

## Exceptions

**Exception `T:System.ArgumentException`:** The status describes success or the explanation is empty.

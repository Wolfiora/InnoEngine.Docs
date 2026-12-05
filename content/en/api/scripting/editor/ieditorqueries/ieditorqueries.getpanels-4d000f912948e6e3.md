---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4d000f912948e6e3c2c6c93d4190343060fc43751fdbf44b1b09948877b3b7f8
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorQueries.GetPanels(System.Int32,System.Int32)
title: IEditorQueries.GetPanels
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 1ad2d872150cbba613055b93b95d504c67b3adfd1016ba54a9739f3147fb6b7b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** The non-negative number of declarations to skip.

**Parameter `count`:** The positive maximum number of declarations to return.

## Returns

Detached snapshots; a host without panel contributions returns an empty page.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The offset or count is invalid.

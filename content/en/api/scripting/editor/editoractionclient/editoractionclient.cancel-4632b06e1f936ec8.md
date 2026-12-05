---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4632b06e1f936ec89332272fc771f4880555cdf3719a1f22296566cfa897e33a
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionClient.Cancel(System.Guid)
title: EditorActionClient.Cancel
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 6b03799fa157811c53e3a617bb0ef4c6aba3a771e1fcc0eaca85bdf0c8f9f487
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operationID`:** The owned pending operation.

## Returns

Success after rollback, or a failure preserving ownership when rollback can be retried.

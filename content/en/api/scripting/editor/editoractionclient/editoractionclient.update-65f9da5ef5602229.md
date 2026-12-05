---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.65f9da5ef5602229bc9e57ebc563b1b5d60866a9fce97f966a058bcddc1cd583
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionClient.Update(System.Guid,InnoEditor.Interactions.EditorActionRequest,System.Threading.CancellationToken)
title: EditorActionClient.Update
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: f011ecd96bda69e8849cbb5df822dbc58c679638c15e8c25e5c55dabeba14d0c
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operationID`:** The operation returned by BeginEdit; foreign and retired identities are rejected.

**Parameter `request`:** A request whose resolved declaration explicitly permits transactional editing.

**Parameter `cancellationToken`:** Cancellation triggers rollback of the pending edit, including preceding successful updates.

## Returns

The child result. A failed child cancels the entire edit; blocked rollback retains ownership for retry.

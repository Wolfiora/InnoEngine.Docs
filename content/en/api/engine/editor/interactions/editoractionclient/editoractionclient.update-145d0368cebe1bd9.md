---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.145d0368cebe1bd9a508eee4535c8cde072e2bc33d34450b2a038b0d32ec26b8
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionClient.Update(System.Guid,Inno.Editor.Interactions.EditorActionRequest,System.Threading.CancellationToken)
title: EditorActionClient.Update
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 0da76aba93fefc7ccd4fc7bc2a5e69936aac177dad51c2c0a303a6b00cda6faf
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af752b1dfd07c7c0cd0c84d871a3faba15726878b3e88e417cf78a0bb697fc25
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.SelectRange(System.Collections.Generic.IReadOnlyList{Inno.Core.Identity.RuntimeIdentity},Inno.Core.Identity.IdentityObject,System.Boolean)
title: IEditorInteractionHost.SelectRange
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 43d94863267e08b47d2d377e4bddcf3e23a5dbb7f932f9684a8c1e7d7658ff79
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `orderedTargets`:** Runtime identities in the current visible sort and filter order, resolved through Core Identity only when selected.

**Parameter `target`:** The clicked range endpoint, which becomes primary.

**Parameter `additive`:** Whether to preserve existing members outside the selected range.

## Returns

The shared action result after pending presentation edits finish and the explicit range is captured.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The visible targets or endpoint is null.

**Exception `T:System.ArgumentException`:** The endpoint is not in the visible target order.

**Exception `T:System.InvalidOperationException`:** A range identity is unavailable; the current selection remains unchanged.

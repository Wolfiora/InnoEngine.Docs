---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.177349e5066303c6077058f728ad0924cf583545602337f432af89e8035e64a4
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractions.SelectRange(System.Collections.Generic.IReadOnlyList{Inno.Core.Identity.RuntimeIdentity},Inno.Core.Identity.IdentityObject,System.Boolean)
title: EditorInteractions.SelectRange
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6805f197b43734e8a9c3b4c15da9dc6f4bb7f0c23f89c21696d109b5ae3ebeee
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

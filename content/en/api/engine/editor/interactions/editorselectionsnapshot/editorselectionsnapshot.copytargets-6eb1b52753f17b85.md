---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6eb1b52753f17b8500f899fae5711c4ab3bfe3a98ce04ddd66c596c135c7265c
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorSelectionSnapshot.CopyTargets``1(Inno.Editor.Interactions.EditorContext,System.Collections.Generic.ICollection{``0})
title: EditorSelectionSnapshot.CopyTargets
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5c147b5d35f45739138d33a758f0aa2d718e14903108c68a68ef23af7d95c47b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TTarget`:** The target type accepted by the current presenter.

## Parameters

**Parameter `context`:** The active workspace supplying the original identity domains.

**Parameter `destination`:** A temporary caller-owned collection to clear and fill.

## Returns

The number of currently available compatible targets; missing members remain represented by this snapshot.

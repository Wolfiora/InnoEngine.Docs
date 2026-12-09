---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bfd886d7a2e7d15b31d867113c5e8e31824d94b4a3a5ad1d4644c5f4ebc6de8c
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModal.Prepare(InnoEditor.Interactions.EditorContext,System.Numerics.Vector2)
title: EditorModal.Prepare
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: b47b74a000d6dcd70adde69b10fec827e5c193638591836bffb65fd3393b9378
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The owner-thread editor context for this frame.

**Parameter `availableContentSize`:** The bounded content area in current presentation coordinates, already scaled.

## Returns

The required content size, or null for an explicitly sized window.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The context is null.

**Exception `T:System.ArgumentOutOfRangeException`:** The available extent is not finite and positive.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9935ca9587b05f6263559fc5515733d547370fb04f239b5f50099cee9b2f9200
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorSelectionSnapshot.CopyTargets``1(InnoEditor.Interactions.EditorContext,System.Collections.Generic.ICollection{``0})
title: EditorSelectionSnapshot.CopyTargets
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 1332ed1f2e074508f1e3397d837278eb40897e1c956fec879ed805a6c525a339
apiScope: Editor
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

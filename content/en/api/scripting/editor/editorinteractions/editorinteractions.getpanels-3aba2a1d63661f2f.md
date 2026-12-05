---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3aba2a1d63661f2f78633c94da7ec7e71cdc0bb0d101b7f8b886eaafc146f049
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInteractions.GetPanels(System.Int32,System.Int32)
title: EditorInteractions.GetPanels
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 6236a53c139be13c13a65bf71127a36f3a3d66caea3ee374a4e3f863eb506e07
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

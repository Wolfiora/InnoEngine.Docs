---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c432f35a4a98dbfab4216f1849c32063158e89f072989fde811a642525d33da5
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.RemoveLayoutSection(System.String)
title: EditorContext.RemoveLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 89897e9fc213cbc40e7f7bf5097e870ec066bfe9d4de329b3d0ca1d652fd940d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sectionName`:** The section name without its INI header syntax.

## Returns

`true` when an existing section was removed.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `sectionName` is empty or cannot be represented in the layout.

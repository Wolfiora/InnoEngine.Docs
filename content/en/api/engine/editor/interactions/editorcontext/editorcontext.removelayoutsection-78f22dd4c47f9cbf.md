---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.78f22dd4c47f9cbfacc35e4d6496caee42ebe4875c9c76084256e89d6a3696eb
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContext.RemoveLayoutSection(System.String)
title: EditorContext.RemoveLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 7850d9cc9b6e16720c23a83ff21fa1e1a647e18391faf4d47a33924eb258882f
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5f9f9ec3c89f9c1e34a290ad7498b96109456193859686084cf21dd4f89d2efb
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.TryGetLayoutSection(System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}@)
title: EditorContext.TryGetLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ba36a4b50adbcac329ae84180e61f1fdf38fda69bc9c0569bf1680bc25556832
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sectionName`:** The section name without its INI header syntax.

**Parameter `values`:** The copied values when the section exists.

## Returns

`true` when the requested section exists.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `sectionName` is empty or cannot be represented in the layout.

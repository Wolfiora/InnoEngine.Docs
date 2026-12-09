---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b1a80397cb78883816b9dba0aa3cad1059d9a87a1096660b429b0f10cfb3cf1c
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContext.TryGetLayoutSection(System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}@)
title: EditorContext.TryGetLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: fb6a199f05324f46017d32c8bb7851e24b05cb59cc2e9bdd2960d37f16ef9588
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

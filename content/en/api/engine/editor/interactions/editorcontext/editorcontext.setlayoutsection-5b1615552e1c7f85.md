---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5b1615552e1c7f85975f12e127d89d919e6d19e6a7adf2691b9cd4586c5070e6
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContext.SetLayoutSection(System.String,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}})
title: EditorContext.SetLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 1bf68251e523089f31aed30e72de09767330e895d3ad156be3faa0abffe1f756
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sectionName`:** The section name without its INI header syntax.

**Parameter `values`:** The complete scalar or JSON-formatted values.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `values` is `null`.

**Exception `T:System.ArgumentException`:** Thrown when a section name, key, or value cannot be represented in the layout.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e58a0abba6eb1560df740b6230d7af3a361e0772ba95339fa6a57509e3370516
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.SetLayoutSection(System.String,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}})
title: EditorContext.SetLayoutSection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: f23da210416e5a5368e3b8cbfc8064a4dd14a534d50f8b3c908b63239367ea1c
apiScope: Editor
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

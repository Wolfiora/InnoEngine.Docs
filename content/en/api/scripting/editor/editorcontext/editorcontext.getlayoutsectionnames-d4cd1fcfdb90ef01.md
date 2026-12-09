---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d4cd1fcfdb90ef013e8d1d9029c05d6cf8f171301e28b402185d2bb35fe2c94b
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.GetLayoutSectionNames(System.String)
title: EditorContext.GetLayoutSectionNames
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 3b530c98b7ce5f357a8611281cb40b458bcb2ce7d316312a6e129d17a047837f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `prefix`:** The prefix to match, or an empty string for every section.

## Returns

A stable sorted snapshot of matching section names.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `prefix` is `null`.

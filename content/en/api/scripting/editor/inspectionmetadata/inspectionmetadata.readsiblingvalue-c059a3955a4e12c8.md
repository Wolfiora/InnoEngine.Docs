---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c059a3955a4e12c8542802b9e192008e846bff86a4a5d24f08fc827b23f84a4b
symbol: scripting:Inno.Editor.Inspection:M:InnoEditor.Inspection.InspectionMetadata.ReadSiblingValue(System.Object,System.String)
title: InspectionMetadata.ReadSiblingValue
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: editor-script
sourceFingerprint: f8f3adfda451652811cff59011df8376997d52d05c8c13891fb06d95a405ce0d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The borrowed inspected instance.

**Parameter `memberName`:** The exact sibling member name.

## Returns

The borrowed value; it must not be retained across generation retirement.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The member is absent, indexed or unreadable.

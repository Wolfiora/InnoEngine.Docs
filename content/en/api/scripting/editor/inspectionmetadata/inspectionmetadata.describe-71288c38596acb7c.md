---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.71288c38596acb7c8e6ebb35387b0a7d78c38804b6c970fcefadcd1a1b0fa7bd
symbol: scripting:Inno.Editor.Inspection:M:InnoEditor.Inspection.InspectionMetadata.Describe(System.Object,System.String,System.Boolean)
title: InspectionMetadata.Describe
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: editor-script
sourceFingerprint: 97992d1a649399a8e2ea3762af7da24359104d0d93b36e3126282bcef137e424
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The borrowed current-generation instance; no reference to it is retained.

**Parameter `memberName`:** The exact declared member name.

**Parameter `readOnly`:** Whether the owning serialization or document contract already forbids assignment.

## Returns

An independently owned neutral description. A missing member throws rather than selecting another member.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The member or a referenced condition cannot be read.

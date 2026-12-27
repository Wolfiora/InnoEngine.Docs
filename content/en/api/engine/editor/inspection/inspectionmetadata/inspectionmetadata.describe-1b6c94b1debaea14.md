---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1b6c94b1debaea14745338879dc481edc03025f5a1448551fcd7aebf60cda414
symbol: engine:Inno.Editor.Inspection:M:Inno.Editor.Inspection.InspectionMetadata.Describe(System.Object,System.String,System.Boolean)
title: InspectionMetadata.Describe
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: source-clr
sourceFingerprint: 419908120f98359aeebc18b70a5ee19c5f8b4aad7154bbc82eeb093258f44cda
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

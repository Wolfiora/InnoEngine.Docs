---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1b6c94b1debaea14745338879dc481edc03025f5a1448551fcd7aebf60cda414
symbol: engine:Inno.Editor.Inspection:M:Inno.Editor.Inspection.InspectionMetadata.Describe(System.Object,System.String,System.Boolean)
title: InspectionMetadata.Describe
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: source-clr
sourceFingerprint: c0ee20fd785ecfa4538a33a4941b7783cead4b396f303ab7f7d5fa27fd9635de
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

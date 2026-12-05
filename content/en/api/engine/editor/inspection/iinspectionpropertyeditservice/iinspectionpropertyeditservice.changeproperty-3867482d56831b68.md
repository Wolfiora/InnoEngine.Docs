---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3867482d56831b68450e38a3f5ee1b6783fe3c82eb88d1c90029ef75b5b3a549
symbol: engine:Inno.Editor.Inspection:M:Inno.Editor.Inspection.IInspectionPropertyEditService.ChangeProperty(System.Object,System.String,System.Object,System.String,System.String,System.String)
title: IInspectionPropertyEditService.ChangeProperty
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: source-clr
sourceFingerprint: 0f7d1f7224b563c9e5409353dc3d529629ef5041aea959d2bfd7bb7dac0174a0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The domain object that owns the root serialized property.

**Parameter `propertyName`:** The exact root serialized member name.

**Parameter `value`:** Proposed root value; the owner validates and copies it before publication.

**Parameter `historyName`:** The user-facing name for the resulting history entry.

**Parameter `mergeKey`:** The current shared gesture key, or null for a discrete edit.

**Parameter `componentName`:** An optional public value component; null replaces the complete root value.

## Returns

`true` when the value changed and the owning feature recorded the edit; otherwise, `false`.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `owner` is `null`.

**Exception `T:System.ArgumentException`:** Thrown when `propertyName` or `historyName` is empty.

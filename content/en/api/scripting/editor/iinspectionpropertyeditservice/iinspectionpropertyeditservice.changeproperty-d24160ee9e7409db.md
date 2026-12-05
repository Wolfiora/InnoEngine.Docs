---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d24160ee9e7409dbe3da160a52241ef2a6f7862e593dc168bab6180881f5fd6b
symbol: scripting:Inno.Editor.Inspection:M:InnoEditor.Inspection.IInspectionPropertyEditService.ChangeProperty(System.Object,System.String,System.Object,System.String,System.String,System.String)
title: IInspectionPropertyEditService.ChangeProperty
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: editor-script
sourceFingerprint: 75f0b365466a705fcb5691724e55eb9e43dd2b9760fe58519287435c08e28e34
apiScope: Editor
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f514e09f684d576f0452cee2fb51314008c6cef1cf24992231aaa9d994c02ac4
symbol: scripting:Inno.Editor.Inspection:M:InnoEditor.Inspection.IInspectionPropertyEditService.CreateDraft(System.Object,System.String,System.Object)
title: IInspectionPropertyEditService.CreateDraft
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: editor-script
sourceFingerprint: bcf37d06b398247b59a441127d0ef7ab0c8a1b250a90bc831568bedb371aff60
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The current owner that supplies the reference and serialization scope.

**Parameter `propertyName`:** Exact declared root property name.

**Parameter `value`:** Borrowed current value, which must not be mutated by presentation.

## Returns

An editable value copy. Canonical scene and asset references remain borrowed read-only references. Callers must not retain the candidate beyond the current owner generation.

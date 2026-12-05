---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8b3ec773b9d4b422cc05255284003cad289894238cc55b64457a033c37699177
symbol: engine:Inno.Editor.Inspection:M:Inno.Editor.Inspection.IInspectionPropertyEditService.CreateDraft(System.Object,System.String,System.Object)
title: IInspectionPropertyEditService.CreateDraft
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: source-clr
sourceFingerprint: 7d6c3a8789b9329be7d8ba99c929437d99e2c59f55d4d37c4ed515dc9255e8ec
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

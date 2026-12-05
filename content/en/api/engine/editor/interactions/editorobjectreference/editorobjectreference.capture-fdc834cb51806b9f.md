---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fdc834cb51806b9f0c698820588ecdeb6fcb483dd71300eaf0ad41d7a4bf427f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorObjectReference.Capture(Inno.Core.Identity.IdentityObject)
title: EditorObjectReference.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f1eacbd8517759a4b69f6194a806ccbc77cba804733755caa42bf64025847f6b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The borrowed live object.

## Returns

An immutable reference that remains readable after the object retires.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The target no longer belongs to a live identity domain.

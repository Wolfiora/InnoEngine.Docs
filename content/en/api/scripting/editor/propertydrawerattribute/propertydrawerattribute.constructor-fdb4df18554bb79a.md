---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fdb4df18554bb79af05cc74fb7dcc52c499d1b867f7ac893bb8231853b833134
symbol: scripting:Inno.Editor.Inspection.ImGui:M:InnoEditor.Inspection.ImGui.PropertyDrawerAttribute.#ctor(System.Type,System.Boolean,System.Int32)
title: PropertyDrawerAttribute.Constructor
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: editor-script
sourceFingerprint: bfd04092702197ad12012545b33f56abc7cb194a05bd9f4458784e691330f486
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The declared serialized property type handled by the drawer.

**Parameter `useForChildren`:** Whether the drawer may handle assignable derived property types.

**Parameter `priority`:** The tie-breaking priority after exactness and inheritance distance.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `targetType` is `null`.

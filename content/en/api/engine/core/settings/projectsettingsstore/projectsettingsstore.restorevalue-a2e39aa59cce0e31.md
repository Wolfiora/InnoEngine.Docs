---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a2e39aa59cce0e31b3fca4fa196df0bb792d0370674d6c4427ce0f720184d194
symbol: engine:Inno.Core.Settings:M:Inno.Core.Settings.ProjectSettingsStore.RestoreValue(Inno.Core.Settings.ProjectSettingID,System.ReadOnlySpan{System.Byte})
title: ProjectSettingsStore.RestoreValue
kind: api
owners:
- Inno.Core.Settings
apiSurface: source-clr
sourceFingerprint: e8a187fab5f683181f514c7ab2ac2592fe228bbb3961844826bfb65ec48d93a0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The active setting protocol whose exact value type is required.

**Parameter `data`:** Borrowed property bytes from CaptureValue; malformed, incompatible and unknown properties are rejected.

## Returns

A caller-owned candidate. No override is published, no file is written and the effective revision does not change.

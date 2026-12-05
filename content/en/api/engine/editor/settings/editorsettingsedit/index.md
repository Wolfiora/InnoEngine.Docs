---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b3e050df799d0eb1f4c3a799a9c40e633c46aa64bae74f2965b7a96f9fb7e1ef
symbol: engine:Inno.Editor.Settings:T:Inno.Editor.Settings.EditorSettingsEdit
title: EditorSettingsEdit
kind: api
owners:
- Inno.Editor.Settings
apiSurface: source-clr
sourceFingerprint: c3d48c9f32724f200555f6e92ef5bf78c6bdf2f920b3096c0b6adb1b32ad8e01
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Execute through SettingsActionIDs.C\_APPLY\_EDITOR on the workspace thread. Capturing the request copies values through Core Serialization. A changed owner revision or definition generation rejects the batch before persistence.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b3e050df799d0eb1f4c3a799a9c40e633c46aa64bae74f2965b7a96f9fb7e1ef
symbol: engine:Inno.Editor.Settings:T:Inno.Editor.Settings.EditorSettingsEdit
title: EditorSettingsEdit
kind: api
owners:
- Inno.Editor.Settings
apiSurface: source-clr
sourceFingerprint: 8770ec860c82f84feb6020c2b0c170ee383131a40b0fa824f0a6279effe919c3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Execute through SettingsActionIDs.APPLY\_EDITOR on the workspace thread. Capturing the request copies values through Core Serialization. A changed owner revision or definition generation rejects the batch before persistence.

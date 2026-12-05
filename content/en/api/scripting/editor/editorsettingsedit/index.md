---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3dd52bc3558fd0c973cac83e29e32603f5b4cb07638d81a86bd6d0fb09924b27
symbol: scripting:Inno.Editor.Settings:T:InnoEditor.Settings.EditorSettingsEdit
title: EditorSettingsEdit
kind: api
owners:
- Inno.Editor.Settings
apiSurface: editor-script
sourceFingerprint: f66f5758cfd922e8cdd29c13f5384ce1134940b1982cfd217771b48e27b6e8a1
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Execute through SettingsActionIDs.C\_APPLY\_EDITOR on the workspace thread. Capturing the request copies values through Core Serialization. A changed owner revision or definition generation rejects the batch before persistence.

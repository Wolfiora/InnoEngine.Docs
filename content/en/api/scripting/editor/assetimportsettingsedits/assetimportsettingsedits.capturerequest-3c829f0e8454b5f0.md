---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3c829f0e8454b5f0af48a5af480f6436e31bdb7a9989b71e0131ca62f6a3f243
symbol: scripting:Inno.Editor.Assets:M:InnoEditor.Assets.AssetImportSettingsEdits.CaptureRequest(InnoEngine.Serialization.ISerializable,System.String)
title: AssetImportSettingsEdits.CaptureRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: editor-script
sourceFingerprint: 379783f7aab8d8f5a2b687d016824ed728750256e64897f8a7ff0fd08a25f6c6
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `settings`:** Current-generation detached settings. The returned request retains only neutral bytes and identities.

**Parameter `expectedFingerprint`:** Sidecar fingerprint observed before the caller began editing; intervening changes reject execution.

## Returns

A caller-owned argument for AssetActionIDs.C\_IMPORT\_SETTINGS, with an explicit asset entry target.

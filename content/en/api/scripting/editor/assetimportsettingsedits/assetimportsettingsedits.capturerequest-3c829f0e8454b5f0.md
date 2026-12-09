---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3c829f0e8454b5f0af48a5af480f6436e31bdb7a9989b71e0131ca62f6a3f243
symbol: scripting:Inno.Editor.Assets:M:InnoEditor.Assets.AssetImportSettingsEdits.CaptureRequest(InnoEngine.Serialization.ISerializable,System.String)
title: AssetImportSettingsEdits.CaptureRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: editor-script
sourceFingerprint: e80a52aeaded8aebc3283626b7108016e0aeecd383628e412b2c65b1171201e6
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

A caller-owned argument for AssetActionIDs.IMPORT\_SETTINGS, with an explicit asset entry target.

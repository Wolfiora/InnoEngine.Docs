---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7dfad8d479c556ccd574ee9d1093c74cba8a9ec592743b0776a8d227187ff634
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetImportSettingsEdits.CaptureRequest(Inno.Core.Serialization.ISerializable,System.String)
title: AssetImportSettingsEdits.CaptureRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: f26fa632ab90399b65bef2ce09afb8c2fe554682edb1cfd54d22acfe5d1a62df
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.031b02b9a79710c633f6dba34fa5ae7fef0d99f99ac2e9a9f58c2ec4f183e5ef
symbol: scripting:Inno.Assets.Pipeline:M:InnoEditor.Assets.EditorAssets.SaveChildSettings(InnoEngine.Assets.AssetPath,System.String,InnoEngine.Serialization.ISerializable,System.String)
title: EditorAssets.SaveChildSettings
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: editor-script
sourceFingerprint: 1efacdeac6fe3466761647151e71391bf79606097a4d595b8a6866722488ebec
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** The writable primary asset's source path.

**Parameter `contributorID`:** The producer registration ID.

**Parameter `settings`:** Updated settings of the producer's declared type, or null to restore defaults.

**Parameter `expectedFingerprint`:** The source metadata fingerprint read with the settings.

## Returns

True when the import succeeded; false when the saved settings failed import.

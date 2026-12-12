---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b09308a8a7bf1d48f9a9072ad3887ae6eb4720afcec1145b64e3e71d6ae37c48
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.EditorAssets.SaveChildSettings(Inno.Assets.AssetPath,System.String,Inno.Core.Serialization.ISerializable,System.String)
title: EditorAssets.SaveChildSettings
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 4b0f09968ea01745b3858849ee65fa0571268f67469db10bcc15ade14d747dfb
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

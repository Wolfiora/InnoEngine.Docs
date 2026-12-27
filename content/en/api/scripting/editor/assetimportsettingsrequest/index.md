---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8b234149dbfa7bb6e6cc17b54355af9f7b6786f8481b4eef70987bc7b50bde9d
symbol: scripting:Inno.Editor.Assets:T:InnoEditor.Assets.AssetImportSettingsRequest
title: AssetImportSettingsRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: editor-script
sourceFingerprint: c567e727f0be6bd192ef9a6f306d85b8497f4e27c365c7a132a4b0e446a6cb81
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Query `assets/import-settings` by persistent asset identity before staging new property bytes. Execution validates the current importer type and fingerprint before writing. Import failure is reported separately from persistence.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1580c292f243dfc473789229f4c61dfd5670d5c806d9b8399b5559df3e99d669
symbol: engine:Inno.Editor.Assets:T:Inno.Editor.Assets.AssetImportSettingsRequest
title: AssetImportSettingsRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 976ccf4d3974497f6f17d2ea1668bc4fe0cc228c03da2bd0f8c2b3a9bf9fed46
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Query `assets/import-settings` by persistent asset identity before staging new property bytes. Execution validates the current importer type and fingerprint before writing. Import failure is reported separately from persistence.

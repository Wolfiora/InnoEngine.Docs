---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e60fa49ebc643cdb69987c07b5f3d26b96619c44e48c60e544f32c53933795d4
symbol: scripting:Inno.Editor.Assets:T:InnoEditor.Assets.AssetCreationRequest
title: AssetCreationRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: editor-script
sourceFingerprint: a62ff30c5d1abb19694678aa9435fa0ec4dc12aae7891acf8a16955ff96d2fe8
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The caller owns this mutable value. Action requests and deferred menus copy it through Core Serialization. The destination is source-relative; installed read-only sources are rejected by the Assets owner.

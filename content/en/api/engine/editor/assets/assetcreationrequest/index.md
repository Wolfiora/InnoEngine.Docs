---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.37a7eb87357e79d889707378911e91caa9a73f3e7b8c8debb3fe77a82542dc46
symbol: engine:Inno.Editor.Assets:T:Inno.Editor.Assets.AssetCreationRequest
title: AssetCreationRequest
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 2cc82ebfb3defba0e22601ec471090f970d3ccf819e9eac36165b2f847baf851
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The caller owns this mutable value. Action requests and deferred menus copy it through Core Serialization. The destination is source-relative; installed read-only sources are rejected by the Assets owner.

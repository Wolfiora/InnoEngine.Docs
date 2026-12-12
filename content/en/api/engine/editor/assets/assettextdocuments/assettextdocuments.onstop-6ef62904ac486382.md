---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6ef62904ac486382f17bdf33738d40a03258f39a94963796757c820b75f55a91
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetTextDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: AssetTextDocuments.OnStop
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 027c1be5a6be243d717b1ad67ec0b3562b634f2773c4b61c8e0d2913f4e55204
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being stopped.

## Remarks

This includes partial startup compensation. Pending retirement must throw RetirementPendingException and preserve unfinished ownership; completed steps must be idempotent across retries.

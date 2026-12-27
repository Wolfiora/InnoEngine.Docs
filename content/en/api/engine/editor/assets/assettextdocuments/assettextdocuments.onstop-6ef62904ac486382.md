---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6ef62904ac486382f17bdf33738d40a03258f39a94963796757c820b75f55a91
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetTextDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: AssetTextDocuments.OnStop
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 74aa6e59d367c69231dcbb7bac6301396fa522238a9e4b938b47fce27c5e900c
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9d89781c462cf966aa02b7f720e168d6253a24128de22c8b6c8116b5bfdf957d
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.DataAssetDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: DataAssetDocuments.OnStop
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 40b67a272a066c40d526f0b93c17168bbf013331a945da9ffa9a5daf5bc063b8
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

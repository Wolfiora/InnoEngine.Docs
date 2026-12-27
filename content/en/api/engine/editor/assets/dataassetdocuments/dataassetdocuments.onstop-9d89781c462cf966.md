---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9d89781c462cf966aa02b7f720e168d6253a24128de22c8b6c8116b5bfdf957d
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.DataAssetDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: DataAssetDocuments.OnStop
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: 9f2840ad05a01c836b584605167df46e9921170567a601894891b5565e0063af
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

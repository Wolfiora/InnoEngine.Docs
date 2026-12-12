---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.baedef92ed2089f53e0dc8b7c6ffa7da4401e0b0536fa3e99687a7b805b65f84
symbol: engine:Inno.Editor.Animation:M:Inno.Editor.Animation.AnimationDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: AnimationDocuments.OnStop
kind: api
owners:
- Inno.Editor.Animation
apiSurface: source-clr
sourceFingerprint: 922476876da2216308d70c02ba839f64d8df1e6f139c93011e0d128575c5a6db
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

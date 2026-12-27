---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.baedef92ed2089f53e0dc8b7c6ffa7da4401e0b0536fa3e99687a7b805b65f84
symbol: engine:Inno.Editor.Animation:M:Inno.Editor.Animation.AnimationDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: AnimationDocuments.OnStop
kind: api
owners:
- Inno.Editor.Animation
apiSurface: source-clr
sourceFingerprint: 4d63cbef9749ef8f2f748b5797c1500c73ea83564ae6a0df1f8cc5899d34a8df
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

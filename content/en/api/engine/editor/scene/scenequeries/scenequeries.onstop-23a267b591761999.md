---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.23a267b5917619990d6d254804b6b4d53981e4dfa4c2ca61591ea89fcb22529e
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.OnStop(Inno.Editor.Core.EditorContext)
title: SceneQueries.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 5628a59a8b32b6f9493ad0539b384120e3a75900dc82d2a907165795e9c5193e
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

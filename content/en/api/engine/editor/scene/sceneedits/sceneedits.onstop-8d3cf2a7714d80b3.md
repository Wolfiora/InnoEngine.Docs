---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8d3cf2a7714d80b333997ab58a4bdd73f242f67ca13cfbb63f8d1be0acdf9265
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.OnStop(Inno.Editor.Interactions.EditorContext)
title: SceneEdits.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 1f4a3691a252c70dd4a7567786ba017a0a7701840b3780cca3fd1171f4c47f75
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

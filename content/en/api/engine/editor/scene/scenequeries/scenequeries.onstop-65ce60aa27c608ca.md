---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.65ce60aa27c608ca7c7bc283f9939e17b5ccd8a4d62f57c97e0c9f8169e6f797
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.OnStop(Inno.Editor.Interactions.EditorContext)
title: SceneQueries.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: b933529a3a715b1b7f6b7571253c102df419954f456f312e8ffb55924c792412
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

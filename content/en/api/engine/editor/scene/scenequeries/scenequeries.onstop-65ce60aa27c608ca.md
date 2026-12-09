---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.65ce60aa27c608ca7c7bc283f9939e17b5ccd8a4d62f57c97e0c9f8169e6f797
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.OnStop(Inno.Editor.Interactions.EditorContext)
title: SceneQueries.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: cd1b96c485aab3d9e9951cb40710452181b742cbe67fc8527009d6fd2de60d8c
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

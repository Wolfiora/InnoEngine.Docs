---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eb21830c14cb0e495b89712923fba1c70704a0a9123474f112db4eb2fdeb5986
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.OnStop(InnoEditor.Core.EditorContext)
title: SceneQueries.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: d3a92d4c048e67247cf3f10583fe9f87c5f0d16114f37389854b5691b32e46c8
apiScope: Editor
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.77fe713dca4f14c363fe22fc7f2328b790ba15b349fbce3fae77cf53114183bd
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.OpenPreview(Inno.Scripting.Execution.ScriptExecutionPreviewStart)
title: ScriptExecutionSession.OpenPreview
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 8d3c081694e913fdb88b8206970e4e202d634fda723bf6fd4d234589ab87ca74
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** One authored scene with an optional seed and initializer. The payload is borrowed until this call returns.

## Returns

An owner-thread preview. Dispose it when the requesting client closes or the generation changes.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0491eb2c4acbc34e0058e7c3b1971af24bb3cdfe065aad91361d156a1c4bf806
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModule.OnStop(InnoEditor.Interactions.EditorContext)
title: EditorModule.OnStop
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: fe6fd8162e95307a1165685837c5ccddade8af55ede73d5f8257a95ca41cbd05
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

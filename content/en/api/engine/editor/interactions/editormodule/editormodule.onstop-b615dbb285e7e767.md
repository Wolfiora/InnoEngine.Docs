---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b615dbb285e7e767f60a13599178cf508ef6d05b277c152f7c525af72b79064a
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.OnStop(Inno.Editor.Interactions.EditorContext)
title: EditorModule.OnStop
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: da9b868696f918353ab0c2be7373ee9a6c21e2c791a60a72d325e064d7abfc3d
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

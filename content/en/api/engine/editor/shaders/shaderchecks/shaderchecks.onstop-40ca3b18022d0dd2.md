---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.40ca3b18022d0dd2f033f6f6c0ff7093bbefada09582b3523d137935cf6fb1cb
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderChecks.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderChecks.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 1280ccb5b320c1d4ccd775ea3e8ed5be060f9ff8bfecd797b46b5df28d002626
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

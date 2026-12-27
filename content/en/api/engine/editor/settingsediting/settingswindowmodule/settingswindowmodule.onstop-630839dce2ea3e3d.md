---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.630839dce2ea3e3dbecb6ccaa029a43bdc8763c9cc74f95863bc1db284d457f1
symbol: engine:Inno.Editor.SettingsEditing:M:Inno.Editor.SettingsEditing.SettingsWindowModule.OnStop(Inno.Editor.Interactions.EditorContext)
title: SettingsWindowModule.OnStop
kind: api
owners:
- Inno.Editor.SettingsEditing
apiSurface: source-clr
sourceFingerprint: facb8215d30fef22cfb97ff5dc4925cc2de63d3e4b297048d5762a825030df75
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0151ee281d424ba8a33b3718a84b7c452125d30593f81efde9d11197e0b7158e
symbol: engine:Inno.Editor.Settings:M:Inno.Editor.Settings.ProjectSettingsEditor.OnStop(Inno.Editor.Interactions.EditorContext)
title: ProjectSettingsEditor.OnStop
kind: api
owners:
- Inno.Editor.Settings
apiSurface: source-clr
sourceFingerprint: e19d78237f53a4b04f5de7b44cf837017c2d3566af049cee041580256de249d6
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

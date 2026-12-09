---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.532fae7b793843ca18f90474b8a5c4ec2237cb1577717f1f481a0b0d189091ea
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.OnStop(InnoEditor.Interactions.EditorContext)
title: SceneQueries.OnStop
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: f3c7e402d166fa594ea62079adc8d0ad01ea0ed649661f2928006010c4641993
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

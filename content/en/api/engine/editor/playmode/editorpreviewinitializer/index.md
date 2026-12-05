---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a0e98f1c797ae5891c0fa25bb490971f212ef412d9ca590693c5984205c5ade9
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorPreviewInitializer
title: EditorPreviewInitializer
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: d439dd70e7dea8acb2dc4af80d3b8c03e95a9e71c23a056a92e254c34a1d96b8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Declare a stable type identity and a public parameterless constructor. Discovery uses the existing type catalog. Initialization runs on the preview owner thread inside its RuntimeSession execution scope, before scene activation and its first tick. The candidate is not loaded yet: mutate its ordinary members, but do not load it, retain it, start unowned work or use APIs requiring a loaded scene. Exceptions reject this candidate without stopping previously published previews.

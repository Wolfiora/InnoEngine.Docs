---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a7fd86b42969de894766129674961a0df12cdb8d7112e1c39f6e5d0d998f3116
symbol: scripting:Inno.Editor.PlayMode:T:InnoEditor.PlayMode.EditorPreviewInitializer
title: EditorPreviewInitializer
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: 013b7d9a27b432d903385192354f09c6bfea6cafb411134d22f7eafa53e28353
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Declare a stable type identity and a public parameterless constructor. Discovery uses the existing type catalog. Initialization runs on the preview owner thread inside its RuntimeSession execution scope, before scene activation and its first tick. The candidate is not loaded yet: mutate its ordinary members, but do not load it, retain it, start unowned work or use APIs requiring a loaded scene. Exceptions reject this candidate without stopping previously published previews.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e3d031279552bd22cc46fefb5bd3cf43921cff64bff3037cde10dc952a949ee
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorShortcutArguments
title: EditorShortcutArguments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 62a03d0fdce373581ed4f5b6a6a05db5ef0dbae27ceed3ae260c36d91852adc6
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Instances belong to the existing extension generation and use its ordinary constructor dependencies and retirement. Capture runs synchronously on the workspace thread with the generation pinned, both for labels and keyboard dispatch. It must be read-only and must not retain the borrowed context. Feature actions never depend on this binding.

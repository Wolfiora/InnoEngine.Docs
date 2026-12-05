---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ce9c79b863c9852f5b3f39231e3b431b979fa8746367a6a1549856602e81d093
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorShortcutArguments
title: EditorShortcutArguments
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 108d4e15e7cea769fdddd7a251589cccc06aede41075e93fc0dec4852956eb62
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Instances belong to the existing extension generation and use its ordinary constructor dependencies and retirement. Capture runs synchronously on the workspace thread with the generation pinned, both for labels and keyboard dispatch. It must be read-only and must not retain the borrowed context. Feature actions never depend on this binding.

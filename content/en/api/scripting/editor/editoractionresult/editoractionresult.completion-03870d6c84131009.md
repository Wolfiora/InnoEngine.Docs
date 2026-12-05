---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.03870d6c8413100966784c2b01157a0818818507b82df8be016ed169261236e8
symbol: scripting:Inno.Editor.Interactions:P:InnoEditor.Interactions.EditorActionResult.completion
title: EditorActionResult.completion
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: fb7c6107ab5d14078d858f2b90823082b7de85d4064d106b50c3d8fc92d720a3
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The task produces a result that is never `F:InnoEditor.Interactions.EditorActionStatus.Running`. Transports observe its completion on the Editor owner thread; callers that do not await it observe only that the action was accepted.

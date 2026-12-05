---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d5a573ef6f50dd3fe54194064361e8a8fd721eda110dfdd394ba44c3635bddc7
symbol: engine:Inno.Editor.Interactions:P:Inno.Editor.Interactions.EditorActionResult.completion
title: EditorActionResult.completion
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: fa22ae9833b4439229bfa589616306f7b5cec3ae256be4574b5e85ce6f2afcb9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The task produces a result that is never `F:Inno.Editor.Interactions.EditorActionStatus.Running`. Transports observe its completion on the Editor owner thread; callers that do not await it observe only that the action was accepted.

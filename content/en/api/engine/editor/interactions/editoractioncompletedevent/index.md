---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.da51fcdb9aa94661df77c98c5acb370b3a0afdb4801d9cf9cec83c1dc0084c48
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorActionCompletedEvent
title: EditorActionCompletedEvent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 2b62b92ebaf88ff4138b2fc6a3c7bdc4b7f8da3788590f144141ac9a6fbbe4be
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The event is emitted once for an immediate success or when a later owner-thread flush observes a successful pending completion. It is never emitted by a task-completion callback. Failed, canceled and still-running results are not reported. The immutable result does not retain plugin instances. An enclosing transaction may still roll back; resolve returned identities again before using them. Subscribers own and retire their Core Event hubs. Observer failures are diagnosed separately and cannot change the action result.

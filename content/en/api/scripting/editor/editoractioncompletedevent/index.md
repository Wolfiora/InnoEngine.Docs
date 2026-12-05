---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f199fa58ba668f6b5b2f736fd36c8be00088044de81bae789101bc267766e52c
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorActionCompletedEvent
title: EditorActionCompletedEvent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 186e05b7287a24771e65e41c91e2e428cdea4a086d429856d76f850e723481ab
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The event is emitted once for an immediate success or when a later owner-thread flush observes a successful pending completion. It is never emitted by a task-completion callback. Failed, canceled and still-running results are not reported. The immutable result does not retain plugin instances. An enclosing transaction may still roll back; resolve returned identities again before using them. Subscribers own and retire their Core Event hubs. Observer failures are diagnosed separately and cannot change the action result.

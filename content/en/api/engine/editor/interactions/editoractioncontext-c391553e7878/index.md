---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.interactions.75920a6c5895965a
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorActionContext
title: EditorActionContext
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 1dbf44fbe4f854ddf794a31aca184adfa24190654ff9ccac62a2949824011f53
contracts:
- api.projects.inno-editor-interactions#generation-and-lifetime-contracts

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

The typed action contexts derive from this class to add a strongly typed target or argument. It has no overridable members. Targets and history are borrowed for the owner-thread callback. Declare domain services as constructor dependencies; this context does not expose the Editor host, presentation state or a service locator.

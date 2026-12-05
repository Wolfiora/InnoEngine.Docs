---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.editor.interactions.editor-script.c070ef3df20cb723
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorActionContext
title: EditorActionContext
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: b545069cfc9a32ee7f6c6f18da5013de7b0208d8684f6b836ffb23cb5ceb8825
apiScope: Editor
contracts:
- api.projects.inno-editor-interactions#generation-and-lifetime-contracts
- manual.scripting.use-script-api

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Remarks

The typed action contexts derive from this class to add a strongly typed target or argument. It has no overridable members. Targets and history are borrowed for the owner-thread callback. Declare domain services as constructor dependencies; this context does not expose the Editor host, presentation state or a service locator.

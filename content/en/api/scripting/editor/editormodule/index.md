---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2ddec390ad48f5bb39726cd0707dda9529d0bf5cdf29ed876118bf6b2da14d5a
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorModule
title: EditorModule
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 23640015203558e5637079cdc3252fc994b694ce7f0ca6e749fdd53668db2a7f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Declare a public parameterless constructor. Cache services and dependencies from OnStart only until OnStop. Unsubscribe from events, stop background work and release resources acquired by the module in OnStop. The host discards stopped instances. Persistent `T:InnoEngine.Serialization.SerializablePropertyAttribute` members are restored before startup. The editor saves them under the module's declared ID in the project.

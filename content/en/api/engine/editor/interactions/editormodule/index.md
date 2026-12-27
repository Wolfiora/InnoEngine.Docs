---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2a62d25b2611f347807866d75bc5883334ee9f736a7cc31cb91b2b8e7d79ba01
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorModule
title: EditorModule
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a65fc369c098d606006c6f37ce0eb85444f5c4c61553010697fd5e7a74415c46
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Declare a public parameterless constructor. Cache services and dependencies from OnStart only until OnStop. Unsubscribe from events, stop background work and release resources acquired by the module in OnStop. The host discards stopped instances. Persistent `T:Inno.Core.Serialization.SerializablePropertyAttribute` members are restored before startup. The editor saves them under the module's declared ID in the project.

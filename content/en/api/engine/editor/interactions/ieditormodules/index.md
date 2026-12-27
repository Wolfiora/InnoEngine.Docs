---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1ad2a9828a3bad4b15db2ef8c7f0a31bf7e092907d7e31e5475a845d143de467
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.IEditorModules
title: IEditorModules
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 00e9f1e88b6362a14c60ebc901fe1196359ca635ecf5ba7fe2e95a6a494ecb6e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A request made from `T:Inno.Editor.Interactions.EditorModule` start callbacks starts a registered target module on demand and records it as a dependency of the caller. Dependencies start before, update before and stop after their dependents. A module retrieved during start may be cached until the caller's stop callback; stopped instances are discarded and a later start uses new instances. Quarantined modules are unavailable.

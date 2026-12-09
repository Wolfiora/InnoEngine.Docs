---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1ad2a9828a3bad4b15db2ef8c7f0a31bf7e092907d7e31e5475a845d143de467
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.IEditorModules
title: IEditorModules
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: fb66078e9169b8b96c42a0e6cbe5b96c4019d1b70e612a4850644b1e6813ca5b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

During startup, a module becomes available when its start callback returns successfully. During shutdown, remaining started modules stay available through their stop callback. Quarantined modules are unavailable.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.99ed6dbc9776d5b2ed00d84bd7df46545702dfacb6cf2af0e86ffca254f28f94
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.IEditorShutdownParticipant
title: IEditorShutdownParticipant
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 7188838f7811343a2c0a8c6bfc817b9efb80b70ab80af2b33325b912661e73d3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The runtime invokes participants on its owner thread after a retryable action-client retirement barrier and before extension-catalog shutdown. Implementations advance only their own resources without running editor updates.

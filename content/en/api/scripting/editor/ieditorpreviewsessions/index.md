---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f91a6f2c52091fec6601ef4c5b8a1a501b0fce547cfd5fb5dae98cbca680cad5
symbol: scripting:Inno.Editor.PlayMode:T:InnoEditor.PlayMode.IEditorPreviewSessions
title: IEditorPreviewSessions
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: d3dd13e256a0e509bcd042f20ec8dcd05250fef0e7da2202a6d1dc71a303de1a
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Query on the workspace owner thread. Start, pause, step and stop through the declared preview actions; read snapshots do not transfer lifetime ownership. Disposing the requesting action client retires its previews.

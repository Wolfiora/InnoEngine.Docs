---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab37fe92018158fc0d4f64d8960bbe682db2d0282cf073b092e54faced031586
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.IEditorPreviewSessions
title: IEditorPreviewSessions
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 4cbd76e8bb7973ff8490865ea60b72eb8a60b45a914af52b60b421250ec437ce
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Query on the workspace owner thread. Start, pause, step and stop through the declared preview actions; read snapshots do not transfer lifetime ownership. Disposing the requesting action client retires its previews.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ce1c818203dcc70b4141f87e5c9c3161447c99a1de65a3804116ce045a64a270
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorPreviewOptions
title: EditorPreviewOptions
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: c813f508018ac648fe0474d7a942dc84d8ef89c6adf2662d281ebfd2ca49f3b6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This composition boundary is not a script API. The factory must provide independent input and transient storage; it must never borrow the ordinary game's input queue or persistent sandbox. Resources added to the lifetime retire after the session and its subsystems. Preview simulation is owner-thread driven.

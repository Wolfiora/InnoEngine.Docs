---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.84aa649cfb913dca30a370a36e727f9747fa363bc054267f4e83b33df697c9e4
symbol: scripting:Inno.Editor.Interactions:P:InnoEditor.Interactions.EditorActionContext.clientID
title: EditorActionContext.clientID
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 72948fc9c1fa4da32e080d0ba0bba5ffc9be9471528ec21a995da13982b686a3
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Features use this identity to authorize client-owned activities. It is not a cross-workspace handle. Actions creating activities must reject an empty identity and retire them when the client disconnects.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.be72f9dbc1fb6aaca3c12862470ed2087a13a308d1ec7e27e909aff270fbddf1
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorActionRequest
title: EditorActionRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: d7cb259baeba1c4f48956d5f6822359832a387d7302914bf1d1f4273d8f89b1f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Targets are resolved in the receiving Editor session. Arguments use Core Serialization and are decoded only against a matching action declaration in the current generation. Creating or retaining a request does not acquire a document, history transaction or extension lease.

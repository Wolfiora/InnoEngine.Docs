---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.102bf0291714d964eace723524ce18ecd24b05097b934275e8aef93e19cb0899
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorActionClient
title: EditorActionClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 8abca222f71c652900db488b5c763449d8a79f352ea5e41bead17921085a6036
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Every method runs on the workspace owner thread. Dispose on disconnect or panel retirement. The existing history serializes pending edits: other clients may query snapshots, but cannot write into or finish this client's transaction. Plugin replacement cancels pending edits before services retire.

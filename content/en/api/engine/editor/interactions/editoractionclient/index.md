---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.12e09ed4af27bd7a3b02fea8f8fb38624c7a2f7a63e0c01ae02d5605e3a0528f
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorActionClient
title: EditorActionClient
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: cd310e4c58484957c7df0ce9d20e2e68c3b7d95f96d028e600e22e625e8adeeb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Every method runs on the workspace owner thread. Dispose on disconnect or panel retirement. The existing history serializes pending edits: other clients may query snapshots, but cannot write into or finish this client's transaction. Plugin replacement cancels pending edits before services retire.

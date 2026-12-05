---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.aad1d6874b3d4cc83cbf379a2eab688cac89933d1ab5462e1060b1679ff36ca2
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorQuery
title: EditorQuery
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 012c0992bb6a1afff7e6ab0c90db108ccccb4d5cc064445223a45088d3b02934
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Queries run on the Editor owner thread, must not record History, open documents or change domain state, and return independently owned neutral snapshots that remain readable after later edits or plugin retirement. Derive from ``T:Inno.Editor.Interactions.EditorQuery`1`` or ``T:Inno.Editor.Interactions.EditorQuery`2``.

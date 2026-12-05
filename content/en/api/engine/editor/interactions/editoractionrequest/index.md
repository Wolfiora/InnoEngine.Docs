---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e380ae0b1965ba029b4507f68b501fa19342c7a7b604516251154a3cdbeede1e
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorActionRequest
title: EditorActionRequest
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 9ed1cb73889d3b2312d61db166510e57c0d7fd9cd66a13f4cf56229415ee40d5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Targets are resolved in the receiving Editor session. Arguments use Core Serialization and are decoded only against a matching action declaration in the current generation. Creating or retaining a request does not acquire a document, history transaction or extension lease.

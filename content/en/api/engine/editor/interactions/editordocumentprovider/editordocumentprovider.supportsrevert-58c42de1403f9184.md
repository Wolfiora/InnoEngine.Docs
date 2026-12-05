---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.58c42de1403f91848390115e67ddefa5b9be2d166bf44941a5897b52dbc16abc
symbol: engine:Inno.Editor.Interactions:P:Inno.Editor.Interactions.EditorDocumentProvider.supportsRevert
title: EditorDocumentProvider.supportsRevert
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d7f40cc273f3c6e46a91faeb063283ed54282295d4f93a61d7645f66d01897a9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A supporting provider records every draft mutation before returning success or failure. Revert must not write source files or perform effects that cannot be compensated by the workspace history.

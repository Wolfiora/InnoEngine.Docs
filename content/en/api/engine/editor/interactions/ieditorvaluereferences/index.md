---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a274803b6477b8038a1dda01ff1ec0cf341d06d6a4959ff6a8f50d992bffc61a
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.IEditorValueReferences
title: IEditorValueReferences
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 433943c701550ed6a18d4371b279ffd83e67b7b82b08b20c9ba85bb07da063b7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This infrastructure contract does not discover objects or select CLR types. Implementations validate their owning session and current identities, borrow canonical objects and throw when a reference is unavailable. The value codec never retains this resolver. Use only on the domain owner thread.

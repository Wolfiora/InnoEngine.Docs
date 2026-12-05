---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6cf48b5217bb250c3c1fa89e405148b3c2107affcf35ee6119626d5fca381442
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorOperationSnapshot
title: EditorOperationSnapshot
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f64a33694e1fc3eee113a2fbb4fe95e123e7f0d8ebcfb4e0803a026929b6bf07
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operationID`:** The identity returned by the owning client's begin request.

**Parameter `clientID`:** The action client that owns the edit; only that client may update, commit or cancel it.

**Parameter `name`:** The History name the edit commits under.

**Parameter `generation`:** The extension catalog generation the edit began in; a newer active generation means it is retiring.

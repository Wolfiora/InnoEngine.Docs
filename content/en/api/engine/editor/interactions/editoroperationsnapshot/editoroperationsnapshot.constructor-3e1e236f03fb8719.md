---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3e1e236f03fb871911b29d5cbaf61f33506e0a8871a3eaf53ff41c6c335dff0c
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorOperationSnapshot.#ctor(System.Guid,System.Guid,System.String,System.Guid)
title: EditorOperationSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a19b22ef23016f319715ae232726a209b2e81bcc0ae6ba42b7d80c1d24b6c538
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d6807fcc52a837cab2ef3c1d004992e2364c86bbf5868503ef287922004f6f84
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorOperationSnapshot.#ctor(System.Guid,System.Guid,System.String,System.Guid)
title: EditorOperationSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 345113e50bbca81a2e47866efbedd649eb0195b6a58f4cb1f4e280e2ff8eaa54
apiScope: Editor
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

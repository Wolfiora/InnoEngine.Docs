---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0129d0eb302e0f667104a1ef081abfd352cd003431f17cbfc518d8e6300283b
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorOperationSnapshot
title: EditorOperationSnapshot
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 9dc31b0f0b105bee27cdb09b6db844a4947e8e9836ae882ef676a8dcf1ac576e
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

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4d6c99298c5de55fec384fbea5fe745d61d397cdb40c3a4ffb2e12a9af463476
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractionRuntime.RunPresentationCallback(System.Action)
title: EditorInteractionRuntime.RunPresentationCallback
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5f213b6531815cd0331f06212993b6c4f186a3a35f67df2a3b9829b0f194d1db
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `callback`:** The presentation work to complete before returning to the native dispatcher.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The callback is null.

**Exception `T:System.ObjectDisposedException`:** The runtime has been disposed.

**Exception `T:System.InvalidOperationException`:** The runtime is retiring.

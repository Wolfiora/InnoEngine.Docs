---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3ccab892bb59f63cc216e89c6caf119a20d46c84d857f06e6c0a23cbd510bb95
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.TryAcquireVirtualFocus(System.String,System.Guid,System.UInt64)
title: EditorViewportInputs.TryAcquireVirtualFocus
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 5679d874b3aa144206a585f28debde306276e1ac927dc9a4f3d122e0d79466cd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** The registered Play or Preview endpoint.

**Parameter `clientID`:** The non-empty action client identity requesting focus.

**Parameter `generation`:** The generation obtained from the target query.

## Returns

Whether the client acquired focus for the current output.

---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d1f4560ad6440f228c3684cb417fdd923a88914af3be697512ba569c670a1bec
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TryGetDragSource(Inno.Core.Identity.RuntimeIdentity,Inno.Core.Identity.IdentityObject@)
title: IEditorInteractionHost.TryGetDragSource
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 7c22cd0356d318cc826b0c66b56a58e21bcdb3c875708e4d67865413719cd089
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `identity`:** The domain-qualified runtime identity carried by the drag protocol.

**Parameter `source`:** The currently registered drag source when resolution succeeds.

## Returns

`true` when the identity is active and resolves to a live source; otherwise, `false`.

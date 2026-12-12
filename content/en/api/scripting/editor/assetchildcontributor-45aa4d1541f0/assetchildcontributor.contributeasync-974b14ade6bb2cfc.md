---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.974b14ade6bb2cfcc8a972b7ab73216741c9a2410a494356ff60e23503cf09e3
symbol: scripting:Inno.Assets.Pipeline:M:InnoEditor.Assets.AssetChildContributor`1.ContributeAsync(InnoEditor.Assets.AssetChildContext,InnoEditor.Assets.IAssetChildWriter,System.Threading.CancellationToken)
title: AssetChildContributor<TParent>.ContributeAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: editor-script
sourceFingerprint: b388251e7c2bb740d9147b944fe4a8bcabe157f4897dcebba22f90b180045777
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** Generation-scoped inputs that must not be retained after completion.

**Parameter `children`:** Output writer owned by this contribution and valid only during the call.

**Parameter `cancellationToken`:** Cancellation of the enclosing import.

## Returns

An operation that completes once all children have been staged.

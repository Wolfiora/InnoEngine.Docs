---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e99a0e9e4cdf2f501d6222de29b708e28f348254019eb42f93fd332bfbf593c9
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetChildContributor`1.ContributeAsync(Inno.Assets.Pipeline.AssetChildContext,Inno.Assets.Pipeline.IAssetChildWriter,System.Threading.CancellationToken)
title: AssetChildContributor<TParent>.ContributeAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: de8706230124bec42bb1dc09f9cdf66758c3d498367852a01cb47363e6a59920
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

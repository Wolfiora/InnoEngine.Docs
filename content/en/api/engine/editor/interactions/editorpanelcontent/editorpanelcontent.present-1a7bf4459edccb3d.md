---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1a7bf4459edccb3dce2f5b62d47a22198d83341e523c0261e6b5b88043ab6e8e
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanelContent.Present(System.Action{System.String},System.Action{System.String,System.Action},System.Action{System.String,System.Type,System.Nullable{Inno.Assets.AssetPath},System.String,System.Action{System.String}},System.Func{System.Type,System.Func{System.Action{System.Action},System.Object},System.Action{System.Action},System.Action},System.Action{System.String})
title: EditorPanelContent.Present
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 688c3e4f121e0c862bce02910bd57229ee32cacd4904a4f9c30fbef33226e0f1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `addLabel`:** Creates a label.

**Parameter `addButton`:** Creates a button and binds its queued activation.

**Parameter `addAssetReference`:** Creates an asset reference field.

**Parameter `mountView`:** Checks the declared view type before invoking its factory, mounts the created view, and returns an unmount callback. Return null for unsupported types.

**Parameter `addPropertyRow`:** Places a named row from the current target's host properties, when supported.

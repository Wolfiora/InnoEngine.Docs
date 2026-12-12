---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ea2c4a39778f98c3b5305d0bbc713e3a62904ed68bafdc550a3b7ff0d8c0e322
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanelContent.Present(System.Action{System.String},System.Action{System.String,System.Action},System.Action{System.String,System.Type,System.Nullable{InnoEngine.Assets.AssetPath},System.String,System.Action{System.String}},System.Func{System.Type,System.Func{System.Action{System.Action},System.Object},System.Action{System.Action},System.Action},System.Action{System.String})
title: EditorPanelContent.Present
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ba5072677ed2e20339bdfe336efce3a24f56356b2502fcee7c67e43df61f105c
apiScope: Editor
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

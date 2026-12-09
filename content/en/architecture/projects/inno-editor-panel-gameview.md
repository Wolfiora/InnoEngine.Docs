---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-panel-gameview
symbol: project:Inno.Editor.Panel.GameView
title: Inno.Editor.Panel.GameView
kind: project
owners:
- Inno.Editor.Panel.GameView
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: 7f85f66e15f0466d4f6b69d5a752e7f4e3160fd393c82014f46055b93cde8a15

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Internal host for routed game outputs and focused Play input.
outdated: false
---
# Inno.Editor.Panel.GameView

Internal host for routed game outputs and focused Play input.

Start with the task linked below; assembly names are secondary implementation reference.

## User workflow

[Use the Game View](../../manual/editor/game-view.md) for aspect ratio, HiDPI, input routing and presented-world selection. This panel implements the open kind inno.editor.viewport.game, not a Camera or Scene renderer.

## Implementation and ownership

The panel obtains a content scope from IEditorGameScenePresentation and submits view size and input to the matching output contributors/models. A drawing-only presentation scope selects Play Identity/UI/audio services and restores Edit on exit. It does not move Editor updates or script activation into the Play scope.

EditorGameInputCapture reports viewport identity, image rectangle, foreground hit and focus. The host resolves the actual platform window through IPresentationContext. Held input is released on focus loss/hide/close.

Composition targets resize at a render safe point and are displayed as opaque presentation textures without CPU readback. Pixel-density and content-aspect policy match the deployed Player's GamePresentationSettings. No implicit global Scene is supplied to Rendering Runtime.

## Extension boundary

This project has no public CLR types in the captured source. Extend the content source, output contributor or render model through their owning contracts rather than referencing a private panel implementation. Resource/device and interactive product checks remain separate from an empty public API set.

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/panels/Inno.Editor.Panel.GameView/Inno.Editor.Panel.GameView.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

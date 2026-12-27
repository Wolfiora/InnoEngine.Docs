---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.ui.build-a-hud
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.UI
  - Inno.UI.Runtime
contracts:
  - manual.ui.use-documents

# Authoring metadata. Edit these fields and the text below.
title: Build a HUD on the game overlay
description: Show a UI document over the game in Game View and Player, update its text and react to its buttons.
aliases:
  - hud
  - overlay
  - game ui
---
# Build a HUD on the game overlay

Each Play and Player session owns one overlay context, `UI.hud`. The engine sizes it to the game viewport, updates it every frame and draws it after the scene. A game that only needs a score, a few images and some buttons can use this context and skip the context, update and render steps of [Display and update a UI document](use-documents.md).

## Show a document

1. Author the document; see [Author an RmlUi document](author-rml.md). Give an `id` to every element the script changes or listens to. Check the layout with **Preview UI** in the [Code Editor](../editor/code-editor.md).
2. Reference the imported `UIDocumentAsset` from the script.
3. Call `UI.LoadDocument(UI.hud, asset)` and keep the returned `UIDocumentHandle`.
4. Call `UI.ShowDocument(UI.hud, document)`.

The overlay is created the first time `UI.hud` is read, so a game without a HUD pays nothing for it. Several documents can be shown on it at once.

## Update text, images and state

| Goal | Call |
| --- | --- |
| Change a label, such as the score | `UI.SetText` with the element ID and plain text |
| Show, hide or restyle an element | `UI.SetClass` to switch a class that the stylesheet defines |
| Change an attribute | `UI.SetAttribute` |
| Replace the children of an element with markup | `UI.SetContent` with a `UIDocumentFragment` |
| Supply an image from pixels | `UI.RegisterTexture` with the source name the document uses |

The setters return `false` when the element ID does not exist in that document. Update the HUD when a value changes, not every frame.

## React to buttons

Call `UI.DrainEvents(UI.hud, document)` once per frame and handle each `UIEvent`:

| Member | Meaning |
| --- | --- |
| `type` | `Click`, `Change`, `Submit`, `Focus`, `Blur`, `MouseEnter` or `MouseLeave` |
| `targetID` | `id` of the element that raised the event |
| `document` | The document that owns the element |

Passing the document returns only its events and leaves those of other documents on the overlay pending. A drained event is not delivered again.

The overlay receives input before [input actions](../input/bind-actions.md) are evaluated. A key or button press that the HUD handles does not also trigger an action, so a click on a HUD button does not make the character jump.

## Close the HUD

Call `UI.CloseDocument(UI.hud, document)` when the document is no longer needed, or `UI.HideDocument` to keep it loaded. Do not destroy `UI.hud`: the session owns it and `UI.DestroyContext` rejects it. Handles do not survive the end of the session.

## Troubleshoot

- **Nothing appears:** check that the document was shown, that its body has a size, and the [Console](../editor/console.md) for import or font diagnostics.
- **A setter returns `false`:** the `id` is missing or misspelled in the document.
- **A button does nothing:** the script does not drain events for that document, or another caller drained them first.

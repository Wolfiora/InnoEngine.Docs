---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.editor-modals
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Interactions
  - Inno.Editor.Avalonia
contracts:
  - architecture.editor-generations
exampleMode: host
exampleProjects:
  - Inno.Editor.Interactions

# Authoring metadata. Edit these fields and the text below.
title: Add a modal view
description: Declare a host-owned dialog, describe its content and report
  operation progress.
---
# Add a modal view

A modal is a non-dockable dialog that the host presents above the Editor window. The host owns the window, its position and input blocking. Your extension declares the identity, says when the dialog is visible and describes its content. User actions go back to the feature that owns the operation.

All modal types live in `Inno.Editor.Interactions` and are discovered through `EditorModalAttribute`.

| Base class | Use it for |
| --- | --- |
| `EditorContentModal` | A dialog built from labels, buttons and asset fields that you open and close. |
| `EditorProgressModal` | Progress and cancellation for one running operation. |
| `EditorModal` | The shared contract for visibility and sizing. |

## Show a dialog with content

Derive from `EditorContentModal`, apply `EditorModalAttribute` and describe the content in `BuildContent`. This host-side example compiles in a discovered Editor extension assembly:

```csharp
using Inno.Editor.Interactions;

[EditorModal("example.confirm-reset", "Reset Layout", order: 200)]
public sealed class ConfirmResetModal : EditorContentModal
{
    protected override void BuildContent(
        EditorPanelContent content,
        EditorContext context
    ) {
        content.AddLabel("Reset the panel layout to its default?");
        content.AddButton("Cancel", Close);
    }
}
```

Call `Open` to request presentation on the next available Editor frame and `Close` to withdraw the request. Both run on the Editor owner thread. `Close` discards every queued activation from the visible interval. After the extension generation retires, `Open` throws `ObjectDisposedException`.

A content modal always blocks interaction with the Editor behind it and can be moved. The host builds the content once for each visible interval, before it measures the dialog. See [Build consistent Editor controls](editor-widgets.md) for the builder members.

Use shared Editor actions for changes that participate in History. Do not make `BuildContent` start, cancel or publish an operation.

## Report operation progress

Derive from `EditorProgressModal` when the dialog only shows the state of one operation. Return an `EditorModalProgress` snapshot from `progress`:

| Value | Meaning |
| --- | --- |
| `operationID` | The operation identity within the modal owner. |
| `status` | The stage to display. |
| `fraction` | The completed fraction of the operation. |
| `canCancel` | Whether the operation currently accepts cancellation. |
| `title` | An optional stage title that overrides the modal title for this snapshot. |

The host calls `Cancel(operationID)` with the identity it displayed. Reject a stale identity in your implementation; the operation shown may already have finished. The operation itself stays with its feature owner.

## Control visibility and sizing

`EditorModal` defines the policy the host reads each frame:

- `isVisible` is the owning feature's request to show the dialog.
- `blocksInteraction` defaults to `true`.
- `canMove` and `canResize` default to `false`, which keeps a centered, content-sized dialog.
- `initialSize` and `minimumSize` default to zero. A positive initial width with zero height fixes the width and sizes the height to the content; the reverse fixes the height. Both positive gives an explicit size. Both zero sizes the dialog to its content.
- `allowScrolling` defaults to `true`. Turn it off when child regions own all scrolling.

Sizes must be finite and nonnegative. An invalid policy quarantines the extension for that generation and reports a diagnostic instead of inventing a size.

The host `Prepare` and `Draw` entry points are excluded from script projection. Extensions implement the protected hooks and never call them directly.

## Related guidance

- [Editor generations](../architecture/editor-generations.md) explains activation, quarantine and retirement.
- [Add an Editor panel](editor-panels.md) covers dockable content.

---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.editor.animation
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Animation
  - Inno.Animation
  - Inno.Editor.Avalonia

# Authoring metadata. Edit these fields and the text below.
title: Author an Animation asset
description: Edit clips and keys on the timeline, and connect states, transitions and blend trees in the state machine.
aliases:
  - animation panel
  - state machine
  - blend tree
  - timeline
---
# Author an Animation asset

The Animation panel edits one Animation asset: its clips, the tracks and keys of each clip, and the state machine that chooses between them. The panel is closed by default and docks in the center; open it from the panel menu under Authoring.

## Open an asset

Create an Animation asset (`.ianimation`) with the Animation entry of the asset creation menu in the [File panel](files.md), or open an existing one there. Until a document is open the panel shows "Open or create an Animation from the File Browser."

The panel has two views, **Clip Timeline** and **State Machine**. The status shows `Saved`, `Unsaved changes` or `Read-only`, or the error of the draft. A read-only asset can be inspected and previewed but not changed.

Edits change a draft of the asset. Selecting something in the panel shows its properties in the [Inspector](inspector.md).

## Edit clips on the timeline

A clip holds tracks, and each track animates one binding.

1. Open the context menu of the timeline and select **New Clip**. An asset without clips shows "Create a clip from the Timeline context menu."
2. Select the clip. The Inspector shows **Clip Settings**: Name, Frames, Frames per second and Loop.
3. Select **Add Track…** and pick a binding. Search narrows the list. For a scalar binding that is not listed, enter its binding ID in the **Add Scalar Track** dialog.
4. Open the context menu on a frame of a track and select **Add Key**. **Delete Key** removes the key under the pointer.
5. Select a key to edit its value in the Inspector. The transition to the next key is `Step`, or a curve when the track supports one. In the curve editor, horizontal is segment time and vertical is transition progress.

**Delete Track** and **Delete Clip** are in the context menus of the track and the clip. **Exposure** shows the span that each key covers on the timeline.

The available bindings come from the track editors that Editor features register; see [Add an animation binding](../../extending/animation-bindings.md). A track whose editor is not loaded shows "This track’s editor is unavailable." and keeps its data.

## Build the state machine

The State Machine view shows states as nodes and transitions as edges. **Any State** is a fixed node; a transition drawn from it has no source state.

| Task | How |
| --- | --- |
| Add a state | Context menu on the canvas, **New State** or **New Blend Tree State** |
| Add a transition | Connect one state to another on the canvas |
| Choose the entry state | Context menu on a state, **Set Default** |
| Remove a state or transition | Context menu, **Delete State** or **Delete Transition** |
| Fit the graph in view | **Frame All** |

Select a state to edit its Name, Motion, Speed and Color. Motion is a clip or a blend tree; a state whose clip was deleted shows **Missing Clip**. **Use Automatic Color** returns the node to its default color, and **Reset** restores the last applied properties.

Select a transition to edit:

- **Has Exit Time** and **Normalized Exit Time**: the transition waits until the source state reaches that fraction of its motion.
- The transition duration.
- One condition per Bool parameter: `Ignore`, `True` or `False`. `Ignore` removes the condition for that parameter. Every remaining condition must hold.

**Parameters** lists the Float and Bool parameters of the asset. Bool parameters drive transition conditions and Float parameters drive blend trees.

## Blend clips with a blend tree

A blend tree mixes clips by one Float parameter.

1. In the State Machine view, select **New Blend Tree** or **New Blend Tree State**.
2. Open the tree with **Open Blend Tree**, or by opening its state node.
3. Select the tree and choose its **Float Parameter** in the Inspector.
4. Select **Add Motion** and set the **Clip** and **Threshold** of each motion. **Add Motion** is unavailable until the tree has a Float parameter and the asset has at least one clip.

**Remove Motion** removes the selected motion and **Delete Blend Tree** removes the tree.

## Preview

The **Preview** section plays the selected clip, state or blend tree with **Play** and **Stop**. **Preview values** sets the parameter values the preview uses. A clip without visual tracks shows "No visual tracks to preview".

In Play Mode the State Machine view follows the running game instead. Select an object that has one active playback of this asset; the graph then highlights the current state and the progress of the active transition. Otherwise the panel shows "Select an object with one active playback of this animation".

## Related tasks

- [Drive an animation state machine](../animation/control-state-machines.md)
- [Play a clip against an explicit target](../animation/play-clips.md)
- [Present a state graph](../../extending/graph-canvas.md)

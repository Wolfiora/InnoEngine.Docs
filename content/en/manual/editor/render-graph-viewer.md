---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.editor.render-graph-viewer
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Rendering
  - Inno.Editor.Avalonia
  - Inno.Rendering

# Authoring metadata. Edit these fields and the text below.
title: Inspect a Render Graph frame
description: Capture one compiled frame and read which passes read and write each resource.
aliases:
  - render graph viewer
  - frame capture
---
# Inspect a Render Graph frame

The Render Graph Viewer shows one captured frame of the Editor rendering host as a matrix of resources and passes. Use it to find out why a pass was culled, which pass last wrote a texture, or how long a transient resource stays alive. The panel is closed by default; open it from the panel menu under Diagnostics. It docks at the bottom.

## Capture a frame

Select **Capture frame**. The panel requests a capture of the next final graph the rendering host builds and shows "Waiting for the next compiled frame…" until that frame completes. The result replaces the previous capture and clears the selection.

The panel displays a capture, not a live graph. Later frames do not change it; capture again after changing the Scene, a material or a feature. When the panel opens it shows the latest completed capture if one exists, otherwise "No frame captured".

The status line shows the frame index and the number of scheduled passes. If the graph failed to compile, it shows "Compilation failed" and the panel opens the frame diagnostics. A capture request that fails or is canceled leaves the previous capture in place and reports the reason in the status line.

## Read the matrix

Each row is a resource and each column is a pass, in the order the graph lists them. A cell is marked where the pass uses the resource:

| Mark | Meaning |
| --- | --- |
| R | The pass reads the resource |
| W | The pass writes the resource |
| RW | The pass reads and writes the resource |
| Band without a mark | The resource is alive between two accesses |

A pass header shows its execution number and kind, for example `#3 · Raster`. A pass the compiler removed shows `Culled`. In a frame that failed to compile, passes without an execution number show `Unscheduled`.

## Narrow the view

- The pass filter limits columns to Raster, Compute or Copy passes.
- The resource filter limits rows to textures, buffers, imported resources or transient resources.
- **Find pass or resource** matches names without regard to case. A matching pass keeps the resources it uses, and a matching resource keeps the passes that use it.
- **Culled passes** appears when a successful frame has culled passes. They are hidden until you select it.

When the filters leave nothing to show, select **Reset filters**.

## Inspect a selection

Select a pass header, a resource row or a cell. The details pane sits beside the matrix when the panel is at least 700 pixels wide and below it otherwise.

| Selection | Details |
| --- | --- |
| Pass | Execution number or culled state, kind, phase, attachments with their load and store actions, whether it clears the presentation target, and each resource it uses |
| Resource | Imported or transient ownership, texture size and format or buffer element count and stride, physical slot when one was assigned, and every pass that uses it |
| Cell | The access and usage kinds of that pass on that resource, with its attachments |

Names are shown by their last segment; the pane adds the qualified name when it differs. Diagnostics that concern the selection are listed with it. **Diagnostics (n)** lists every diagnostic of the frame with its severity, code and message.

## Limits

The viewer reads the snapshot the rendering host recorded. It does not show texture contents, GPU timings or draw calls, and it cannot change the graph. For how a frame is declared and compiled, see [Render frame](../../architecture/render-frame.md).

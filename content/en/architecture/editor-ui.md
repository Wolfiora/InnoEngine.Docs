---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: architecture.editor-ui
kind: explanation

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Core
  - Inno.Editor.Interactions
  - Inno.Editor.Avalonia
contracts:
  - architecture.editor-generations
  - architecture.ownership

# Authoring metadata. Edit these fields and the text below.
title: How Editor interactions reach engine state
description: Follow one command, gesture or frame through feature, History,
  presentation and host ownership.
---
# How Editor interactions reach engine state

The Editor separates the meaning of an operation from how it is displayed. A Panel composes existing feature services and presentation. A feature owns the actual mutation, validation, recovery and neutral History payload. The host coordinates extension generations and lifetime.

## Follow the execution path

| Boundary | Responsibility |
| --- | --- |
| Foundation | Core Identity, Events, IO and Serialization. |
| Editor Core | Frame, statistic, code-editing and reload coordination values. |
| Editor Interactions | Context, extension lifecycle, actions, queries, selection, gestures, History and document protocols. |
| Features | Asset, Scene, Shader, scripting, export and other domain operations. |
| Presentation | The Avalonia workbench: windows, docking, input routing, theme and the concrete panel views. |
| Hosting | Product-independent startup, owner lifetime and publication coordination. |

Features do not depend on Panels or the presentation framework. Panels do not use each other as service containers. Graph documents do not acquire Shader/Rendering semantics merely because Shader Editor displays them. The engine's architecture checks enforce these directions; runtime tests separately verify the actual execution/lifetime protocol.

## One command model, many presentations

Menus, toolbars, shortcuts and command search use the same Action Query/Execute contract. They do not each implement enabled/checked business rules. Static action declarations and menu structure are indexed by extension generation; current selection, Missing/Play/read-only state and dynamic menu parameters remain request inputs.

A queued action resolves its target again. `EditorInteraction` and public drop targets are synchronous request borrows, not cross-frame caches or History payloads. Identity objects resolve through Core Identity; other non-neutral values use weak references. A boxed struct or noncollectible declaring assembly does not prove its contents cannot retain plugin objects.

Input belongs to the current focus, popup, modal or capture owner. Text input must not accidentally dispatch an edit command to a list behind it. The product supplies the platform keyboard policy. See [actions](../extending/editor-actions.md) and [selection](../extending/editor-selection.md).

## A gesture is one reversible domain operation

The first effective continuous sample opens `EditorEditGesture`. Features validate and mutate immediately, recording through the shared History owner. Release commits; Escape rolls back. Selection changes first prepare the current interaction and retain the old selection if preparation fails. Owner close or disappearance of an unfinished control rolls back that gesture.

Command, save, Play and reload boundaries use the existing preparation protocol. Two independent drags are two operations; Boolean/create/delete/reorder actions do not borrow a continuous-value merge key. Batch operations normalize roots, validate every owner and compensate already applied changes on failure.

History stores neutral serialized state, not UI objects or collectible metadata. Missing is a recoverable barrier that preserves bytes and stack position. Query determines current owner/handler availability; Apply performs the actual expected-state check. Earlier samples do not permanently disable Undo just because the live state has advanced. See [History](../extending/editor-history.md) and [asset drafts](../extending/asset-drafts.md).

Multi-object property edits identify the root member and optional scalar component. Scene editing composes values through public fields or Core quaternion operations, retaining each object's independent before-state. The persistent payload remains the same root-property serialization rather than another format.

## Keep presentation state with its owner

`Inno.Editor.Avalonia` owns the Editor's windows, dock layout, theme and panel views. A panel creates one view for each visible interval; the host mounts it, moves focus out of it on close and disposes it. A view cannot outlive its interval, and a view from a reloadable assembly cannot register Avalonia properties or routed events that would retain the retired assembly.

Extensions that do not reference the presentation describe their content through `EditorPanelContent`. Queued callbacks run on the Editor owner thread and only while their visible interval is active. A failed extension is quarantined for its generation; it cannot reset another owner's state to recover.

The theme covers semantic surfaces, focus, errors and reusable controls. Console, Hierarchy, Settings and Inspector-specific presentation stays inside the presentation project and does not become a script API. See [Editor controls](../extending/editor-widgets.md) and [Console customization](../extending/customize-console.md).

## Make large views incremental without changing behavior

Filtering, ordering, mouse-range selection and keyboard navigation use one visible sequence. Virtualization retains rename, capture, anchor and focus state. Fixed rows submit the visible range; variable-height Console measurements invalidate on content, width, scale or expansion changes. Views do not allocate permanent state per historical record.

Graph presentation caches neutral IDs/geometry with document revision, generation and scale. Panning uses transforms; local changes invalidate related geometry. Domain controllers still decide what a connection or move means. Drawing callbacks do not enter long-lived caches.

Measure submitted work, allocation, CPU/GC, median/tail frame time and functional results together. Simulated scale tests do not certify every physical DPI device; higher FPS alone is not correctness evidence.

## Persist layout and retire generations separately

The standard host atomically creates the default layout only when `editor.ini` is absent. An existing deliberately empty file is preserved. Default layout has no sample content, Selection, History or plugin-instance state. Normal shutdown captures Module/Panel state, then current docking layout, then atomically writes the neutral document.

Edit and Asset identity domains are registered at startup. Play's independent allocator is routed through a scoped host registration before candidate preparation. Selection, focus, queued actions and drag/drop resolve through that same route; there is no second global live-object table. Release the temporary route only after returning to Edit and restoring selection successfully. This is host composition, not a script allocator-registration API.

Closing a Panel retires its transient controls; closing a document retires its document state. Generation changes release types, delegates and instances through the existing unload barrier. Pending/faulted retirement retains ownership and blocks unsafe transitions. See [generation transactions](editor-generations.md), [panel authoring](../extending/editor-panels.md) and [host documents](../extending/persist-host-documents.md).

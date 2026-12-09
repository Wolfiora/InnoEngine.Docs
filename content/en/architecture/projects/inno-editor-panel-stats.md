---
# Generated metadata. Maintained by project synchronization tooling.
uid: api.projects.inno-editor-panel-stats
symbol: project:Inno.Editor.Panel.Stats
title: Inno.Editor.Panel.Stats
kind: project
owners:
- Inno.Editor.Panel.Stats
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts:
- manual.editor-statistics
- architecture.editor-generations
outdatedFor: 2cff0c305e97068de95bc110cc96e92127e51f8c9c287cd46bfa6ad57c3bce47

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- The discovered Stats panel and its bounded frame-timing presentation.
outdated: false
---
# Inno.Editor.Panel.Stats

This project provides the independently discovered Stats panel. It reads `EditorContext.statistics` and owns a bounded frame-time sampler. It does not own Scene, Assets, Rendering, interaction business logic or a general profiler service.

## Use and extend

[Read and publish Editor statistics](../../manual/editor/statistics.md) explains the user workflow and the contribution protocol. Features publish through Core instead of referencing this implementation. The panel uses its discovery attribute; the application does not maintain a manual panel-registration list.

## Presentation and ownership

The panel groups stable contributions and uses shared section headers, content padding, border metrics and alternating collection-row colors. Long contributor names, pipeline IDs and resolution descriptions wrap inside the value column. The frame graph borrows the panel's own bounded numeric buffers.

Host-driven attach, draw and detach hooks own its lifecycle. A draw failure quarantines this panel; cleanup still follows the shared retirement protocol. The implementation does not retain feature instances through its string-based statistics.

Read the current Editor statistics snapshot when rendering the panel. Its displayed values belong to the frame sampled by the statistics owner.

## API reference

The evaluated assembly has no externally visible types. It declares no script API. The supported extension contract belongs to [Editor Core](inno-editor-core.md), and exposing internal sampler or panel classes is not necessary to contribute a value.

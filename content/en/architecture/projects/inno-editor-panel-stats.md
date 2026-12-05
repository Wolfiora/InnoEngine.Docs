---
# Generated metadata. Maintained by project synchronization tooling.
uid: api.projects.inno-editor-panel-stats
symbol: project:Inno.Editor.Panel.Stats
title: Inno.Editor.Panel.Stats
kind: project
owners:
- Inno.Editor.Panel.Stats
sourceFingerprint: 001c9fb97305c132fafbb779fa3e13d48b4460e1bcc626d92c50a9902fc18ac8
contracts:
- manual.editor-statistics
- architecture.editor-generations
outdatedFor: 340a10a5386b5686eb4e6b1f577586b340ad2005200e6ff459e3342fbb4bf1e4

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

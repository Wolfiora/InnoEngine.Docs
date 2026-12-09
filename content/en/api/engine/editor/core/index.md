---
uid: api.directory.engine.editor.core
title: "Core"
kind: landing
owners: []
---

# Core

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorDisplayNames](editordisplaynames/index.md) | Formats readable Editor labels independently from a native UI context or session. |
| [EditorFrame](editorframe/index.md) | Describes one immutable editor frame. |
| [EditorKeyboardPolicy](editorkeyboardpolicy/index.md) | Supplies immutable keyboard conventions selected by the Editor product composition. |
| [EditorReloadCoordinator](editorreloadcoordinator/index.md) | Coordinates weakly registered editor feature migrations around atomic assembly reload sessions. |
| [EditorStatistic](editorstatistic/index.md) | Describes one immutable, presentation-ready statistic without retaining provider instances or types. |
| [EditorStatisticGroupID](editorstatisticgroupid/index.md) | Identifies one visual group in the editor statistics presentation. |
| [EditorStatisticID](editorstatisticid/index.md) | Identifies one editor statistic across panels, modules, and reloadable extensions. |
| [EditorTypeSpecificity](editortypespecificity/index.md) | Ranks assignable editor extension targets by class ancestry, with interface registrations one step away. |
| [IEditorReloadGuard](ieditorreloadguard/index.md) | Describes whether an editor owner has released the state required for a generation change. |
| [IEditorReloadParticipant](ieditorreloadparticipant/index.md) | Contributes editor-owned live state to an assembly reload without coupling the reload requester to a feature domain. |


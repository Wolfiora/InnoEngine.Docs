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
| [EditorTextAnalysis](editortextanalysis/index.md) | Contains detached language information for the requested revision. |
| [EditorTextCompletion](editortextcompletion/index.md) | Describes a position-specific completion suggestion and its source edit. |
| [EditorTextDiagnostic](editortextdiagnostic/index.md) | Reports a language problem in the current draft. |
| [EditorTextEdit](editortextedit/index.md) | Describes one replacement in an immutable text revision. |
| [EditorTextRange](editortextrange/index.md) | Identifies a UTF-16 range in a single text revision. |
| [EditorTextSnapshot](editortextsnapshot/index.md) | Represents detached text and edit state for one revision of an open Editor document. |
| [EditorTextSpan](editortextspan/index.md) | Assigns a highlighting role to source text. |
| [EditorTextStyle](editortextstyle/index.md) | Identifies an extensible syntax highlighting role independently of the theme. |
| [EditorTextSymbol](editortextsymbol/index.md) | Describes a source symbol offered for completion and hover. |
| [EditorTimelineKey](editortimelinekey/index.md) | Identifies a key on an editor timeline and optionally describes its displayed span. |
| [EditorTypeSpecificity](editortypespecificity/index.md) | Ranks assignable editor extension targets by class ancestry, with interface registrations one step away. |
| [IEditorAuthoringProjection](ieditorauthoringprojection/index.md) | Projects detached authoring contributions into a host-owned registry. |
| [IEditorReloadGuard](ieditorreloadguard/index.md) | Describes whether an editor owner has released the state required for a generation change. |
| [IEditorReloadParticipant](ieditorreloadparticipant/index.md) | Contributes editor-owned live state to an assembly reload without coupling the reload requester to a feature domain. |
| [IEditorTextLanguage](ieditortextlanguage/index.md) | Provides immediate, synchronous language analysis for an Editor draft. |
| [IEditorTextLanguageProvider](ieditortextlanguageprovider/index.md) | Tracks external analysis inputs shared by an Editor text language&#39;s capabilities. |
| [IEditorTextSemanticLanguage](ieditortextsemanticlanguage/index.md) | Opens asynchronous, position-aware analysis for a detached Editor draft. |
| [IEditorTextSemanticRevision](ieditortextsemanticrevision/index.md) | Provides background language queries over one immutable draft revision. |


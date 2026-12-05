---
uid: api.directory.engine.editor.diagnostics
title: "Diagnostics"
kind: landing
owners: []
---

# Diagnostics

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorConsole](editorconsole/index.md) | Owns one editor&#39;s bounded Console history, current diagnostics and grouping. |
| [EditorConsoleActionIDs](editorconsoleactionids/index.md) | Identifies the shared actions for the Editor Console. |
| [EditorConsoleEntryKind](editorconsoleentrykind/index.md) | Identifies the source protocol represented by one editor Console occurrence. |
| [EditorConsoleGroup](editorconsolegroup/index.md) | Groups equivalent Console occurrences regardless of whether they arrived consecutively. |
| [EditorConsoleOccurrence](editorconsoleoccurrence/index.md) | Describes one immutable log or diagnostic occurrence in the editor Console timeline. |
| [EditorConsoleSnapshot](editorconsolesnapshot/index.md) | Provides one immutable and internally consistent view of editor Console state. |
| [EditorLogFilter](editorlogfilter/index.md) | Selects retained Console entries for editor/logs. |
| [EditorLogSnapshot](editorlogsnapshot/index.md) | Describes one retained Console entry, including its stack trace and source location. |
| [IEditorConsole](ieditorconsole/index.md) | Exposes read-only editor Console snapshots and explicit retention controls to editor features. |


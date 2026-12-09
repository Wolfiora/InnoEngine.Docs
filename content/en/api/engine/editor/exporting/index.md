---
uid: api.directory.engine.editor.exporting
title: "Exporting"
kind: landing
owners: []
---

# Exporting

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [BuildSettingsActionIDs](buildsettingsactionids/index.md) | Identifies shared project build-default editing actions. |
| [BuildSettingsEdit](buildsettingsedit/index.md) | Carries detached build defaults and the document captured before staging began. |
| [BuildSettingsEdits](buildsettingsedits/index.md) | Owns reversible project build-default edits independently of export execution and presentation. |
| [EditorExportProgress](editorexportprogress/index.md) | Contains one owner-thread export presentation snapshot. |
| [EditorExportService](editorexportservice/index.md) | Owns asynchronous export, progress, cancellation and retirement independently from presentation. |
| [ExportWindowModule](exportwindowmodule/index.md) | Provides the current export draft and delegates build execution to the session&#39;s export service. |


---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-application
symbol: project:Inno.Editor.Application
title: Inno.Editor.Application
kind: project
owners:
- Inno.Editor.Application
sourceFingerprint: 8643ea1b1d0cff615aab6d555bcd9b0b1c85df65be5edd9366e32129cae6d6ea
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.Application

## Source contracts

### Inno.Editor.Application.EditorExecutionWorkerLaunch (engine)

Identifies the Editor build and private launch entry used by a project's execution process.

### Inno.Editor.Application.EditorHostOptions (engine)

Selects the metadata and Edit session services used by the Editor.

### Inno.Editor.Application.EditorProductSession (engine)

Owns the common engine, project, and Edit session lifecycle shared by Editor products.

### Inno.Editor.Application.EditorProjectComposition (engine)

Supplies the opened project and host owners to product services composed before any runtime session exists.

### Inno.Editor.Application.EditorRenderingHostService (engine)

Bridges Editor viewport consumers and the shared render graph, with optional interactive presentation.


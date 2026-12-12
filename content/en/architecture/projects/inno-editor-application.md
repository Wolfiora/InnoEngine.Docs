---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-application
symbol: project:Inno.Editor.Application
title: Inno.Editor.Application
kind: project
owners:
- Inno.Editor.Application
sourceFingerprint: a816da5ed57e7b7eb0e134475cb97d7fc560169e02d37da7e84e1ab76a3b5c2c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.Application

## Source contracts

### Inno.Editor.Application.EditorHostOptions (engine)

Selects the metadata and Edit session services used by the Editor.

### Inno.Editor.Application.EditorProductSession (engine)

Owns the common engine, project, and Edit session lifecycle shared by Editor products.

### Inno.Editor.Application.EditorProjectComposition (engine)

Supplies the opened project and host owners to product services composed before any runtime session exists.

### Inno.Editor.Application.EditorRenderingHostService (engine)

Bridges Editor viewport consumers and the shared render graph, with optional interactive presentation.


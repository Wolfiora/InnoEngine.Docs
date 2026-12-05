---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-application
symbol: project:Inno.Editor.Application
title: Inno.Editor.Application
kind: project
owners:
- Inno.Editor.Application
sourceFingerprint: 98f3c1d514643daad9b0bcba170ea22d72f4653d0e270aec06db5fcdefa98696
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


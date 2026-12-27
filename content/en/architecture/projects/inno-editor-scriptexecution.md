---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-scriptexecution
symbol: project:Inno.Editor.ScriptExecution
title: Inno.Editor.ScriptExecution
kind: project
owners:
- Inno.Editor.ScriptExecution
sourceFingerprint: 4beed54b106750e1a16c0b2a6eabf80cce7c0b0d5282874a9df17df6472e203d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.ScriptExecution

## Source contracts

### Inno.Editor.ScriptExecution.EditorAuditionState (engine)

Encodes bounded audition state without transferring process-owned handles or PCM.

### Inno.Editor.ScriptExecution.EditorAuthoringModules (engine)

Runs only the project and plugin modules inside an isolated authoring generation. The desktop owns its own editor runtime and receives detached descriptions.

### Inno.Editor.ScriptExecution.EditorExecutionInput (engine)

Encodes detached Editor input for one simulation frame.

### Inno.Editor.ScriptExecution.EditorScriptExecution (engine)

Composes the shipped Editor entry's headless script execution role.

### Inno.Editor.ScriptExecution.IExecutionAnimationSnapshot (engine)

Adapts session-owned Animation slots to the worker checkpoint without retaining generation objects.


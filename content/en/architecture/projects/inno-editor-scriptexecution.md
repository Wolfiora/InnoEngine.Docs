---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-scriptexecution
symbol: project:Inno.Editor.ScriptExecution
title: Inno.Editor.ScriptExecution
kind: project
owners:
- Inno.Editor.ScriptExecution
sourceFingerprint: 8ede163d9b77227759acc00eaa75449d627092c3aa2a0edcff62ddeb980924b0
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


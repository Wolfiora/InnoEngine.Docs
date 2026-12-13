---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-scripting-execution-contracts
symbol: project:Inno.Scripting.Execution.Contracts
title: Inno.Scripting.Execution.Contracts
kind: project
owners:
- Inno.Scripting.Execution.Contracts
sourceFingerprint: 3142e6011758b69fa0e5ea33a1f8c8107a96123b08e8ac04ef3143605ae1a5b8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Scripting.Execution.Contracts

## Source contracts

### Inno.Scripting.Execution.ScriptExecutionChannel (engine)

Exchanges bounded, length-prefixed frames over a private duplex connection. The connection owner must close both streams if a frame operation fails.

### Inno.Scripting.Execution.ScriptExecutionFrame (engine)

Exchanges frame and preparation commands over an authenticated execution channel.

### Inno.Scripting.Execution.ScriptExecutionGeneration (engine)

Identifies the artifact closure prepared by the authenticated candidate.

### Inno.Scripting.Execution.ScriptExecutionHandshake (engine)

Authenticates the first exchange on a private execution connection against a launch secret and verifies that both peers use the same product and contract build.

### Inno.Scripting.Execution.ScriptExecutionIdentity (engine)

Identifies one execution generation for the lifetime of its owning project session.

### Inno.Scripting.Execution.ScriptExecutionModule (engine)

Describes a module in an immutable execution generation.

### Inno.Scripting.Execution.ScriptExecutionPreviewStart (engine)

Carries one detached preview scene and its optional generation-local initialization request.

### Inno.Scripting.Execution.ScriptExecutionRenderedFrame (engine)

Carries a detached game image from a single admitted execution generation.

### Inno.Scripting.Execution.ScriptExecutionSceneJournal (engine)

Tracks one immutable checkpoint for an ordered, single-direction stream on one worker connection. Keep separate journals for capture and candidate restoration. Drop the journal with its stream.

### Inno.Scripting.Execution.ScriptExecutionSceneSet (engine)

Transfers an ordered, detached runtime scene set between execution owners.

### Inno.Scripting.Execution.ScriptExecutionTextInput (engine)

Describes the active text control at the end of a worker frame in logical viewport coordinates.

### Inno.Scripting.Execution.ScriptExecutionWorldCommand (engine)

Identifies an operation addressed to an execution worker's scene world.

### Inno.Scripting.Execution.ScriptExecutionWorldState (engine)

Describes the published worker's world at a simulation frame boundary.


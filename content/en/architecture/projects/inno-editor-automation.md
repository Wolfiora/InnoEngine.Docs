---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-automation
symbol: project:Inno.Editor.Automation
title: Inno.Editor.Automation
kind: project
owners:
- Inno.Editor.Automation
sourceFingerprint: 62dd248f9fd1bcdaaf9cb7fa743c4c9f4749a2b1ea8f8d3b24e7bf2bc77c7612
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.Automation

## Source contracts

### Inno.Editor.Automation.EditorAutomationArtifact (engine)

Describes an action's encoded output, optionally carrying data in the original bounded reply.

### Inno.Editor.Automation.EditorAutomationArtifactDisposition (engine)

Describes whether an artifact is available inline or its bytes were omitted.

### Inno.Editor.Automation.EditorAutomationArtifactDisposition.InlineAvailable (engine)

The artifact bytes are available inline in the response.

### Inno.Editor.Automation.EditorAutomationArtifactDisposition.Omitted (engine)

The artifact bytes were omitted for the specified reason.

### Inno.Editor.Automation.EditorAutomationArtifactOmissionReason (engine)

Specifies why an artifact's inline bytes were omitted.

### Inno.Editor.Automation.EditorAutomationClient (engine)

Owns one same-user connection to an explicitly selected Editor session.

### Inno.Editor.Automation.EditorAutomationDispatcher (engine)

Maps one client's neutral requests to the Editor's existing action, query and History owners.

### Inno.Editor.Automation.EditorAutomationProtocol (engine)

Copies bounded protocol messages using generated neutral contracts without inspecting live engine objects.

### Inno.Editor.Automation.EditorAutomationRequest (engine)

Describes one bounded automation operation without executable code or live Editor objects.

### Inno.Editor.Automation.EditorAutomationResponse (engine)

Owns a neutral protocol outcome independently of live Editor services or plugin generations.

### Inno.Editor.Automation.EditorAutomationServer (engine)

Owns a current-user local endpoint and dispatches queued requests only when the Editor owner pumps it.

### Inno.Editor.Automation.EditorAutomationServerOptions (engine)

Selects bounded resources for a local Editor endpoint; no project or platform service is inferred.

### Inno.Editor.Automation.EditorAutomationSession (engine)

Describes one local Editor endpoint without granting authority over another session or project.

### Inno.Editor.Automation.EditorAutomationSessions (engine)

Publishes and reads current-user discovery records; connecting to the endpoint establishes actual liveness.

### Inno.Editor.Automation.EditorAutomationTarget (engine)

Carries either an exact session-scoped address or a preceding batch action's returned object.

### Inno.Editor.Automation.EditorCliApplication (engine)

Runs requests against an existing Editor session's local automation endpoint.


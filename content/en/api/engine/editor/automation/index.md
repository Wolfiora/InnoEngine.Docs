---
uid: api.directory.engine.editor.automation
title: "Automation"
kind: landing
owners: []
---

# Automation

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorAutomationArtifact](editorautomationartifact/index.md) | Describes an action&#39;s encoded output, optionally carrying data in the original bounded reply. |
| [EditorAutomationArtifactDisposition](editorautomationartifactdisposition/index.md) | Describes whether an artifact is available inline or its bytes were omitted. |
| [EditorAutomationArtifactDisposition.InlineAvailable](inlineavailable/index.md) | The artifact bytes are available inline in the response. |
| [EditorAutomationArtifactDisposition.Omitted](omitted/index.md) | The artifact bytes were omitted for the specified reason. |
| [EditorAutomationArtifactOmissionReason](editorautomationartifactomissionreason/index.md) | Specifies why an artifact&#39;s inline bytes were omitted. |
| [EditorAutomationClient](editorautomationclient/index.md) | Owns one same-user connection to an explicitly selected Editor session. |
| [EditorAutomationDispatcher](editorautomationdispatcher/index.md) | Maps one client&#39;s neutral requests to the Editor&#39;s existing action, query and History owners. |
| [EditorAutomationProtocol](editorautomationprotocol/index.md) | Copies bounded protocol messages using generated neutral contracts without inspecting live engine objects. |
| [EditorAutomationRequest](editorautomationrequest/index.md) | Describes one bounded automation operation without executable code or live Editor objects. |
| [EditorAutomationResponse](editorautomationresponse/index.md) | Owns a neutral protocol outcome independently of live Editor services or plugin generations. |
| [EditorAutomationServer](editorautomationserver/index.md) | Owns a current-user local endpoint and dispatches queued requests only when the Editor owner pumps it. |
| [EditorAutomationServerOptions](editorautomationserveroptions/index.md) | Selects bounded resources for a local Editor endpoint; no project or platform service is inferred. |
| [EditorAutomationSession](editorautomationsession/index.md) | Describes one local Editor endpoint without granting authority over another session or project. |
| [EditorAutomationSessions](editorautomationsessions/index.md) | Publishes and reads current-user discovery records; connecting to the endpoint establishes actual liveness. |
| [EditorAutomationTarget](editorautomationtarget/index.md) | Carries either an exact session-scoped address or a preceding batch action&#39;s returned object. |
| [EditorCliApplication](editorcliapplication/index.md) | Runs requests against an existing Editor session&#39;s local automation endpoint. |


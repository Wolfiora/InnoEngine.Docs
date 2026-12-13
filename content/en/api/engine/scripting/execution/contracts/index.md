---
uid: api.directory.engine.scripting.execution.contracts
title: "Contracts"
kind: landing
owners: []
---

# Contracts

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [ScriptExecutionChannel](scriptexecutionchannel/index.md) | Exchanges bounded, length-prefixed frames over a private duplex connection. The connection owner must close both streams if a frame operation fails. |
| [ScriptExecutionFrame](scriptexecutionframe/index.md) | Exchanges frame and preparation commands over an authenticated execution channel. |
| [ScriptExecutionGeneration](scriptexecutiongeneration/index.md) | Identifies the artifact closure prepared by the authenticated candidate. |
| [ScriptExecutionHandshake](scriptexecutionhandshake/index.md) | Authenticates the first exchange on a private execution connection against a launch secret and verifies that both peers use the same product and contract build. |
| [ScriptExecutionIdentity](scriptexecutionidentity/index.md) | Identifies one execution generation for the lifetime of its owning project session. |
| [ScriptExecutionModule](scriptexecutionmodule/index.md) | Describes a module in an immutable execution generation. |
| [ScriptExecutionPreviewStart](scriptexecutionpreviewstart/index.md) | Carries one detached preview scene and its optional generation-local initialization request. |
| [ScriptExecutionRenderedFrame](scriptexecutionrenderedframe/index.md) | Carries a detached game image from a single admitted execution generation. |
| [ScriptExecutionSceneJournal](scriptexecutionscenejournal/index.md) | Tracks one immutable checkpoint for an ordered, single-direction stream on one worker connection. Keep separate journals for capture and candidate restoration. Drop the journal with its stream. |
| [ScriptExecutionSceneSet](scriptexecutionsceneset/index.md) | Transfers an ordered, detached runtime scene set between execution owners. |
| [ScriptExecutionTextInput](scriptexecutiontextinput/index.md) | Describes the active text control at the end of a worker frame in logical viewport coordinates. |
| [ScriptExecutionWorldCommand](scriptexecutionworldcommand/index.md) | Identifies an operation addressed to an execution worker&#39;s scene world. |
| [ScriptExecutionWorldState](scriptexecutionworldstate/index.md) | Describes the published worker&#39;s world at a simulation frame boundary. |


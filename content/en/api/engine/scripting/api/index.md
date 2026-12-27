---
uid: api.directory.engine.scripting.api
title: "Api"
kind: landing
owners: []
---

# Api

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AuthoringAction](authoringaction/index.md) | Describes an extension command with optional menu placement. |
| [AuthoringActionInput](authoringactioninput/index.md) | Captures the host facts available during a direct action. |
| [AuthoringAnalysis](authoringanalysis/index.md) | Carries text presentation data for the requested revision and caret. |
| [AuthoringCommand](authoringcommand/index.md) | Describes a command contributed by a project extension. |
| [AuthoringCompletion](authoringcompletion/index.md) | Describes a revision-bound text replacement. |
| [AuthoringDependency](authoringdependency/index.md) | Describes a referenced asset without transferring its owner or a live instance. |
| [AuthoringEdit](authoringedit/index.md) | Requests a property edit against the queried target. |
| [AuthoringIcon](authoringicon/index.md) | Associates a type with a configurable authoring font and Unicode glyph. |
| [AuthoringImporter](authoringimporter/index.md) | Declares the source extensions handled by one binary artifact producer. |
| [AuthoringInspector](authoringinspector/index.md) | Declares a labeled property editor in the host inspector. |
| [AuthoringLanguage](authoringlanguage/index.md) | Identifies a text analysis provider. |
| [AuthoringPanel](authoringpanel/index.md) | Describes the host-rendered content of a dockable project panel. |
| [AuthoringPreview](authoringpreview/index.md) | Opens an independent preview of the selected scene for a panel&#39;s visible interval. |
| [AuthoringQuery](authoringquery/index.md) | Carries a frozen query result and target identity for one invocation. |
| [AuthoringReference](authoringreference/index.md) | Declares an asset picker using a stable engine asset type. |
| [AuthoringSetting](authoringsetting/index.md) | Declares one asset reference in the Editor settings document. |
| [AuthoringSource](authoringsource/index.md) | Contains a detached source obtained from the project&#39;s asset catalog. |
| [AuthoringSymbol](authoringsymbol/index.md) | Provides a completion for the submitted text revision. |
| [AuthoringText](authoringtext/index.md) | Copies a single document revision for analysis. |
| [AuthoringTextDiagnostic](authoringtextdiagnostic/index.md) | Describes a problem in a draft. |
| [AuthoringTextQuery](authoringtextquery/index.md) | Describes a read-only project query. |
| [AuthoringTextSpan](authoringtextspan/index.md) | Assigns syntax styles to a range of the current draft. |
| [AuthoringTransition](authoringtransition/index.md) | Describes a detached History operation. |
| [IAuthoringAction](iauthoringaction/index.md) | Provides a targetless action in an isolated project extension. |
| [IAuthoringHandler](iauthoringhandler/index.md) | Implements a worker-local editor command. The host validates and applies the returned batch. |
| [IAuthoringHistory](iauthoringhistory/index.md) | Interprets a neutral History protocol for worker-owned extension state. |
| [IAuthoringImporter](iauthoringimporter/index.md) | Produces a binary runtime artifact in the Authoring worker. |
| [IAuthoringInspector](iauthoringinspector/index.md) | Contributes a host-rendered property inspector for a project type. |
| [IAuthoringLanguage](iauthoringlanguage/index.md) | Computes completions from a detached text revision. |
| [IAuthoringModule](iauthoringmodule/index.md) | Declares an Editor feature and its optional font glyph configuration. |
| [IAuthoringPanel](iauthoringpanel/index.md) | Provides a dockable panel without retaining a host control. |
| [IAuthoringSetting](iauthoringsetting/index.md) | Declares a host-owned persisted asset reference. |
| [IAuthoringTextQuery](iauthoringtextquery/index.md) | Provides a versioned read-only string query. |
| [ScriptingApiExportAttribute](scriptingapiexportattribute/index.md) | Exports one public runtime type to a script compilation profile. |
| [ScriptingApiIgnoreAttribute](scriptingapiignoreattribute/index.md) | Explicitly excludes one otherwise visible member from generated scripting reference assemblies. |
| [ScriptingApiNamespaceAttribute](scriptingapinamespaceattribute/index.md) | Maps a stable script-facing API namespace to one CLR implementation namespace. |
| [ScriptingApiScope](scriptingapiscope/index.md) | Identifies the script compilation profile that receives an exported API. |
| [ScriptingAttachableTypeAttribute](scriptingattachabletypeattribute/index.md) | Marks a script API base type whose concrete script-derived types require stable source-owned identity metadata. |


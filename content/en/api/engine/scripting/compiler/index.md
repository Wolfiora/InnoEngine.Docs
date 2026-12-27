---
uid: api.directory.engine.scripting.compiler
title: "Compiler"
kind: landing
owners: []
---

# Compiler

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [CSharpSampleSourceRewriter](csharpsamplesourcerewriter/index.md) | Gives imported C# sample scripts distinct type identities before their scene assets are remapped. |
| [IScriptCompilationEnvironmentProvider](iscriptcompilationenvironmentprovider/index.md) | Supplies the host-selected framework contract for one compilation or IDE projection operation. |
| [IScriptPresentationCompiler](iscriptpresentationcompiler/index.md) | Compiles presentation resources for Editor assemblies using the interactive host&#39;s toolchain. |
| [LogicalScriptingApiAnalyzer](logicalscriptingapianalyzer/index.md) | Enforces logical scripting namespaces and rejects direct implementation namespace access. |
| [ScriptAssemblyDefinitionAsset](scriptassemblydefinitionasset/index.md) | Defines one project script assembly and its compilation policy. |
| [ScriptAssemblyScope](scriptassemblyscope/index.md) | Identifies whether a project script assembly can use editor-only APIs. |
| [ScriptCodeDeployment](scriptcodedeployment/index.md) | Describes the immutable assembly artifacts and dependency topology of one compiled script code unit. The receiving host chooses how these artifacts enter its code catalog. |
| [ScriptCompilationInputs](scriptcompilationinputs/index.md) | Describes framework references and predefined symbols selected by the authoring host&#39;s SDK. |
| [ScriptCompilationProgress](scriptcompilationprogress/index.md) | Describes monotonic progress through one script compilation. |
| [ScriptCompilationResult](scriptcompilationresult/index.md) | Reports the outputs and diagnostics of one authoring-generation or runtime-deployment script compilation. |
| [ScriptCompilationStageTiming](scriptcompilationstagetiming/index.md) | Describes the elapsed wall time of one completed script compilation stage. |
| [ScriptCompiler](scriptcompiler/index.md) | Produces deterministic runtime and editor script artifacts from one authoring snapshot. |
| [ScriptCompilerOptions](scriptcompileroptions/index.md) | Identifies the project and derived-cache locations used by one script compiler. |
| [ScriptCompilerWorker](scriptcompilerworker/index.md) | Hosts one project&#39;s Roslyn workspace on the private Compiler connection. |
| [ScriptDiagnostic](scriptdiagnostic/index.md) | Represents one source-oriented script compilation diagnostic. |
| [ScriptPackageAsset](scriptpackageasset/index.md) | Represents the exact bytes and origin of one SDK-selected managed package assembly. |
| [ScriptPackageAssets](scriptpackageassets/index.md) | Contains the managed images selected by the host SDK for a package graph. |
| [ScriptPackageReference](scriptpackagereference/index.md) | Identifies one exact SDK package dependency declared by a script assembly. |
| [ScriptPresentationResource](scriptpresentationresource/index.md) | Identifies a staged presentation resource to embed in a script assembly. |
| [ScriptRoleClient](scriptroleclient/index.md) | Owns a single project worker launched through the current executable and its private inherited pipes. |
| [ScriptRoleServer](scriptroleserver/index.md) | Serves authenticated, sequential requests on a private worker&#39;s inherited pipes. |
| [ScriptRuntimeDeploymentInputs](scriptruntimedeploymentinputs/index.md) | Identifies the verified runtime references and registration generators selected by the owning product. |
| [ScriptSourceAsset](scriptsourceasset/index.md) | Describes an imported C# source snapshot and its parse diagnostics. |
| [ScriptWorkerRole](scriptworkerrole/index.md) | Identifies the capability granted to a private scripting connection. |


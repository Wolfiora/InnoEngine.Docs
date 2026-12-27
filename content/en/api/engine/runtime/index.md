---
uid: api.directory.engine.runtime
title: "Runtime"
kind: landing
owners: []
---

# Runtime

Find types in this project category. Each type links to its exact declarations and member contracts.

## Categories

| Category | Purpose |
| --- | --- |
| [Contracts](contracts/index.md) | Neutral subsystem lifecycle, finite frame phases and owned retirement protocols. |
| [Generators](generators/index.md) | Compile-time subsystem, module and factory catalogs with explicit metadata access. |

## Types

| Type | Purpose |
| --- | --- |
| [AnimationPropertyBinding](animationpropertybinding/index.md) | Identifies a writable serialized member on an animation player&#39;s component. |
| [AnimationPropertyChannel](animationpropertychannel/index.md) | Describes a single independently writable part of a property value. |
| [AnimationPropertyChannels](animationpropertychannels/index.md) | Supplies independently animatable channels for a serialized value type. Concrete providers use a stable type identity and a parameterless constructor. |
| [AnimationPropertyTransition](animationpropertytransition-6b6af75da6d5/index.md) | Defines a transition for a serialized property value. Concrete providers use a stable type identity and supply a public parameterless constructor for discovery. |
| [AnimationPropertyTransition&lt;T&gt;](animationpropertytransition-35d46d80069e/index.md) | Adapts the untyped playback contract to a strongly typed property transition. |
| [EngineHost](enginehost/index.md) | Owns application-level engine services and creates isolated runtime sessions. |
| [EngineHostBuilder](enginehostbuilder/index.md) | Collects application-level runtime services before creating an T:Inno.Runtime.EngineHost. |
| [GameCodeAssembly](gamecodeassembly/index.md) | Identifies one immutable code input independently of its physical deployment representation. |
| [GameCodeDeployment](gamecodedeployment/index.md) | Owns a validated, immutable and dependency-ordered logical game code closure. |
| [GameCodeUnit](gamecodeunit/index.md) | Freezes the code ownership, ordered assembly identities and dependencies of one logical code unit. |
| [GamePresentationSettings](gamepresentationsettings/index.md) | Defines the project-wide game presentation area shared by Editor previews and deployed Players. |
| [GamePresentationViewport](gamepresentationviewport/index.md) | Stores one centered game-content region within a presentation surface. |
| [GameRuntimeAssembly](gameruntimeassembly/index.md) | Records a logical assembly identity and the content fingerprint of its build input. |
| [GameRuntimeCodeUnit](gameruntimecodeunit/index.md) | Describes one dependency-ordered managed code unit in a frozen Player generation. |
| [GameRuntimeManifest](gameruntimemanifest/index.md) | Stores the immutable startup contract consumed by a deployed game Player. |
| [GameRuntimePlugin](gameruntimeplugin/index.md) | Stores one Plugin&#39;s runtime-only project setting contribution. |
| [GameTimeSettings](gametimesettings/index.md) | Defines independent presentation and simulation rates for newly started games. |
| [Random](random/index.md) | Provides Unity-style pseudo-random values from the stream of the runtime session bound to the current execution context. |
| [RuntimeContentCatalog](runtimecontentcatalog/index.md) | Describes the single immutable content pack deployed with a Player build. |
| [RuntimeJobExecutionMode](runtimejobexecutionmode/index.md) | Selects how one runtime session executes its frame jobs. |
| [RuntimeManifestEnvelope](runtimemanifestenvelope/index.md) | Frames the serialized runtime manifest with the application identity required before engine startup. |
| [RuntimeModuleFactory](runtimemodulefactory/index.md) | Supplies a fresh built-in session module for each activation. The declaration stays on the module type. External modules are discovered from the active script catalog. |
| [RuntimeModuleInfo](runtimemoduleinfo/index.md) | Detached description of one module or service without live type or instance references. |
| [RuntimeModulePipeline](runtimemodulepipeline/index.md) | Drives a dependency-ordered generation of session modules. |
| [RuntimeProjectSettings](runtimeprojectsettings/index.md) | Opens immutable project settings from a runtime content deployment. |
| [RuntimeScenePreparation](runtimescenepreparation/index.md) | Owns the suspended scene set of a session before its first frame. |
| [RuntimeSceneSnapshot](runtimescenesnapshot/index.md) | Holds immutable scene values in load order without retaining a live session or script generation. |
| [RuntimeServiceSet](runtimeserviceset/index.md) | Resolves a fixed snapshot of session services by assignable contract. |
| [RuntimeSession](runtimesession/index.md) | Owns all mutable simulation, identity, asset, scheduling, and logging state for one isolated execution session. |
| [RuntimeSessionKind](runtimesessionkind/index.md) | Identifies the ownership and lifecycle semantics of an isolated runtime session. |
| [RuntimeSessionOptions](runtimesessionoptions/index.md) | Defines storage, scheduling, and timing policy for one runtime session. |
| [SessionCoroutines](sessioncoroutines/index.md) | Runs owner-bound routines in the current session and script generation. |
| [SessionSnapshots](sessionsnapshots/index.md) | Encodes neutral save-state models and decodes candidates through the current session&#39;s serialization and asset owners. |
| [StaticAssemblyCatalogSource](staticassemblycatalogsource/index.md) | Supplies an explicit linked host closure without runtime assembly probing or dynamic loading. |
| [StaticModuleSource](staticmodulesource/index.md) | Contributes statically linked module code to the same catalog transactions used by authoring hosts. |
| [StaticTypeCatalogSource](statictypecatalogsource/index.md) | Resolves type metadata and factories from linked registrations without runtime type discovery. |
| [Time](time/index.md) | Provides Unity-style timing values for the runtime session bound to the current execution context. |


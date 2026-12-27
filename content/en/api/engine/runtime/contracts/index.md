---
uid: api.directory.engine.runtime.contracts
title: "Contracts"
kind: landing
owners: []
---

# Contracts

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [IRuntimeContent](iruntimecontent/index.md) | Provides content from the owner&#39;s current deployment. |
| [IRuntimeModules](iruntimemodules/index.md) | Provides read-only access to the current owner&#39;s modules. |
| [IRuntimeServices](iruntimeservices/index.md) | Provides read-only access to the current session&#39;s services. |
| [RuntimeContent](runtimecontent/index.md) | Connects a deployment&#39;s artifacts to its current scene read scope. |
| [RuntimeContext](runtimecontext/index.md) | Exposes only foundation services and owner metadata, never a complete RuntimeSession or domain service locator. |
| [RuntimeFixedFrame](runtimefixedframe/index.md) | Provides immutable timing state to one deterministic fixed simulation step. |
| [RuntimeFrame](runtimeframe/index.md) | Provides immutable timing state to one variable runtime frame. |
| [RuntimeModule](runtimemodule/index.md) | Owns the state of one world and fixed simulation steps. Declare a stable ID with T:Inno.Runtime.Contracts.RuntimeModuleAttribute. |
| [RuntimeModuleAttribute](runtimemoduleattribute/index.md) | Registers a T:Inno.Runtime.Contracts.RuntimeModule for each runtime session. |
| [RuntimeModuleDescriptor](runtimemoduledescriptor/index.md) | Describes stable ordering and dependency requirements for one engine module. |
| [RuntimeModuleID](runtimemoduleid/index.md) | Identifies a runtime module by its stable declaration ID. |
| [RuntimeModuleRequirement](runtimemodulerequirement/index.md) | Selects startup failure behavior without changing runtime-frame or retirement error semantics. |


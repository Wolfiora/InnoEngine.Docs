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
| [IRuntimeSubsystem](iruntimesubsystem/index.md) | Participates in the ordered lifecycle of one isolated runtime session. |
| [RuntimeFixedFrame](runtimefixedframe/index.md) | Provides immutable timing state to one deterministic fixed simulation step. |
| [RuntimeFrame](runtimeframe/index.md) | Provides immutable timing state to one variable runtime frame. |
| [RuntimeSubsystem](runtimesubsystem/index.md) | Enforces one control-thread lifecycle while derived runtimes compose their own domain services. |
| [RuntimeSubsystemAttribute](runtimesubsystemattribute/index.md) | Declares the stable identity, owner and dependencies of a runtime subsystem class. |
| [RuntimeSubsystemBinding](runtimesubsystembinding/index.md) | Binds one subsystem declaration to the construction inputs selected by its product or type catalog. The pipeline invokes the constructor once per admitted owner and owns the returned instance. |
| [RuntimeSubsystemContext](runtimesubsystemcontext/index.md) | Exposes only foundation services and owner metadata, never a complete RuntimeSession or domain service locator. |
| [RuntimeSubsystemDescriptor](runtimesubsystemdescriptor/index.md) | Describes stable ordering and dependency requirements for one runtime subsystem. |
| [RuntimeSubsystemID](runtimesubsystemid/index.md) | Identifies one backend-neutral runtime subsystem protocol. |
| [RuntimeSubsystemLifetime](runtimesubsystemlifetime/index.md) | Identifies the exclusive owner that creates and retires a stable engine subsystem. |
| [RuntimeSubsystemRequirement](runtimesubsystemrequirement/index.md) | Selects startup failure behavior without changing runtime-frame or retirement error semantics. |


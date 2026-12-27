---
uid: api.directory.engine.core.execution
title: "Execution"
kind: landing
owners: []
---

# Execution

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [CollectibleObservers&lt;T&gt;](collectibleobservers/index.md) | Owns an event invocation list and detaches plugin callbacks at scope retirement or context unload. |
| [ExecutionBindingManager](executionbindingmanager/index.md) | Owns the process lifetime registry of revocable execution slots for script-facing services. |
| [ExecutionScopeManager](executionscopemanager/index.md) | Owns the process lifetime execution slot map. Each asynchronous flow holds its own immutable view. |
| [ExecutionScopeSnapshot](executionscopesnapshot/index.md) | Borrows the submitting flow&#39;s revocable execution slots for a callback. |
| [ExecutionSlot&lt;TValue&gt;](executionslot/index.md) | Provides an isolated, revocable execution binding whose values never survive scope retirement. |
| [IBackgroundJobs](ibackgroundjobs/index.md) | Admits work whose lifetime is independent of frame completion. |
| [IDedicatedThreadLease](idedicatedthreadlease/index.md) | Retains a dedicated worker claim until the owning service confirms termination. |
| [IDedicatedThreads](idedicatedthreads/index.md) | Supplies bounded long-running threads to owners with an explicit stop protocol. |
| [IParallelJobs](iparalleljobs/index.md) | Executes independent operations with bounded assistance on the calling thread&#39;s behalf. |
| [LifetimeScope](lifetimescope/index.md) | Owns cancellation, tracked work and reverse-order resource retirement for one lifecycle. |
| [OwnerThreadExecution](ownerthreadexecution/index.md) | Runs asynchronous application work while returning its continuations to the calling thread. |
| [RetirementBarrier](retirementbarrier/index.md) | Bounds owner-thread retirement attempts without taking resource ownership or releasing pending dependencies. |
| [RetirementPendingException](retirementpendingexception/index.md) | Reports that cancellation has begun but the owner must retain its dependencies until work drains. |
| [RetirementTimeoutException](retirementtimeoutexception/index.md) | Reports an expired retirement deadline without granting permission to release dependent resources. |


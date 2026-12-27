---
uid: api.directory.engine.core.jobs
title: "Jobs"
kind: landing
owners: []
---

# Jobs

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [DedicatedThreadLease](dedicatedthreadlease/index.md) | Holds one dedicated worker claim until the owner has stopped the loop and joined its thread. |
| [JobComputeRoleStatistics](jobcomputerolestatistics/index.md) | Reports a single role&#39;s contribution to the shared compute allowance. |
| [JobComputeStatistics](jobcomputestatistics/index.md) | Describes worker and child compute grants at one instant across all Jobs load contexts. Foreground helpers and the independent shutdown lane consume no worker grants. |
| [JobExecutionMode](jobexecutionmode/index.md) | Selects the execution strategy owned by a job scheduler. |
| [JobHandle](jobhandle/index.md) | Identifies one slot in one scheduler domain and frame without retaining the scheduler or its callbacks. |
| [JobProcessStatistics](jobprocessstatistics/index.md) | Describes observed operating system usage independently of Jobs concurrency limits. |
| [JobResourceClient](jobresourceclient/index.md) | Submits work against the process admission limits from one application or tool load context. |
| [JobResourceManager](jobresourcemanager/index.md) | Controls compute policy and the active application entry for all participating Jobs clients. |
| [JobScheduler](jobscheduler/index.md) | Owns an isolated frame domain. Jobs and owner callbacks borrow the submitting execution slots. Worker domains share a pool sized to the largest active worker request. |
| [JobSchedulerOptions](jobscheduleroptions/index.md) | Defines frame admission, main-thread queue limits and worker count for one isolated T:Inno.Core.Jobs.JobScheduler. |
| [JobSchedulerStatistics](jobschedulerstatistics/index.md) | Reports lifetime admission and bounded owner-thread queue measurements without retaining job delegates. |
| [OwnedProcess](ownedprocess/index.md) | Owns a child and its quota until confirmed exit or acknowledged independent application handoff. |
| [ProcessComputeLease](processcomputelease/index.md) | Retains compute for one active protocol exchange. The process lifetime is owned separately by Jobs. |
| [ProcessOutput](processoutput/index.md) | Reports a completed tool invocation with both redirected streams. |


---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cc4701ee49fae904776a53d3738a2a08e4cf9ebeb1e82becebee69451ac3e12d
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RetainProcessGroupForAdmission(System.Object)
title: JobResourceClient.RetainProcessGroupForAdmission
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 7e8859a8b510567d60508b8376ef2a4a016132c285e0a6f81f07d2a561906029
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `group`:** The same reference identity used to start the group's children.

## Returns

A scope to dispose in the same logical flow, in reverse acquisition order.

## Remarks

Admission rejects requests that cannot progress beside the group's live grants, including through Jobs IO.

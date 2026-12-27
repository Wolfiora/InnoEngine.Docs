---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.27314ca57f1b08e5315ebaee3542a7e8614e3bec51350df379e05487fc7d131b
symbol: engine:Inno.Core.Jobs:T:Inno.Core.Jobs.JobResourceClient
title: JobResourceClient
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 92c2ed1396d412b8641fae96df19a01c881dcb1b33a6c480e45f11836303ab6b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Independent clients share the process limits through a framework-owned admission table. The derived `T:Inno.Core.Jobs.JobResourceManager` additionally owns process policy and entry admission. Other derived clients must use these same limits and leave shutdown to the current entry.

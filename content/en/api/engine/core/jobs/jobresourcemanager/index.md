---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5d18c95389a00a7e879d2e6bf9ac295b2c45e1323c8c8f9f7677ee0787b54dc7
symbol: engine:Inno.Core.Jobs:T:Inno.Core.Jobs.JobResourceManager
title: JobResourceManager
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: f88d4e745e6c24be1eeb89c0e3037e73aa4220246a032f37959d47dcc537d51a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The default load context owns this policy. Isolated tools use `T:Inno.Core.Jobs.JobResourceClient` to borrow capacity without creating a second owner or holding the application assembly alive.

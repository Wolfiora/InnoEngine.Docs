---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c68a4e1b3b03183bdb92e91e580e9a1a9a0b263aa2dd958131b09896ed3f4209
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.AuthoringModule.#ctor(System.String,System.String,System.String,Inno.Scripting.Api.AuthoringIcon,System.String,System.String,System.String[])
title: AuthoringModule.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: aec161d6ba15e29c4dd565a868d9985bee450acd3d9c89d524849404bad0d21e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Stable configuration key.

**Parameter `name`:** Unqualified module name.

**Parameter `pluginID`:** Owning plugin package, or null for project code.

**Parameter `icon`:** Optional font glyph binding.

**Parameter `typeName`:** Full name of the implementation in the authoring worker.

**Parameter `assembly`:** Simple name of the implementation assembly.

**Parameter `dependencies`:** Module identifiers resolved during startup in the isolated worker. An empty array denotes a running module without dependencies. Metadata-only declarations have no lifecycle and use null.

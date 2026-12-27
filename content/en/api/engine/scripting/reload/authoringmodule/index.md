---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.06078e12b2d539b91d6cd5d20744caad4343d2f63cd52d9c71183286e6f231ed
symbol: engine:Inno.Scripting.Reload:T:Inno.Scripting.Reload.AuthoringModule
title: AuthoringModule
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 6a5b27e76ae8622e25a8fd180bfdd5bece4737046d57aba057b1d5493b6eccde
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

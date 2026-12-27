---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.46bc070d65373a076432ea3c805d2a7892a64ebed96667444db746c1945c8de5
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UICompositionRetirement.#ctor(System.String,System.UInt64,Inno.UI.UIRenderFrame)
title: UICompositionRetirement.Constructor
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: a1ca53dcdc10ac170812af31c63b32a7c2cffcdb3d41a85fc4d08afff9a8c42a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewID`:** The stable view or output identifier being retired.

**Parameter `version`:** The strictly positive, monotonic per-view version assigned to this retirement.

**Parameter `frame`:** The command-free retirement delta releasing all remaining meshes and textures.

## Exceptions

**Exception `T:System.ArgumentException`:** `frame` contains draw commands or new resource allocations.

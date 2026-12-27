---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b1b74b0b1d8e1247fabd451d31940e07c3773c8efc43a39253c131f72894d0ec
symbol: engine:Inno.Runtime:M:Inno.Runtime.GameCodeDeployment.FromManifest(System.Collections.Generic.IReadOnlyList{Inno.Runtime.GameRuntimeCodeUnit})
title: GameCodeDeployment.FromManifest
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 65c43c22cd917bcd98aacf3f7901e5b07b141638e1022844d44fd1439e37582c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `modules`:** Current-format runtime manifest declarations.

## Returns

An immutable logical deployment; invalid declarations fail before activation.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** A declaration or its ownership and dependencies are invalid.

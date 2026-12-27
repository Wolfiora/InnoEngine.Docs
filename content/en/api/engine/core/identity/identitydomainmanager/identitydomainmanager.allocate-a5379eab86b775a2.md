---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a5379eab86b775a2e8682416f815bc4459f184a6d5e091e29bea2da0f00a9245
symbol: engine:Inno.Core.Identity:M:Inno.Core.Identity.IdentityDomainManager.Allocate
title: IdentityDomainManager.Allocate
kind: api
owners:
- Inno.Core.Identity
apiSurface: source-clr
sourceFingerprint: dd961244b52e02ed4fd75e0e636b5a4a2af40dedd80aea5e9021adb11e55894a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A nonzero identifier that remains reserved after the owner has retired.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The process has exhausted its domain identifiers.

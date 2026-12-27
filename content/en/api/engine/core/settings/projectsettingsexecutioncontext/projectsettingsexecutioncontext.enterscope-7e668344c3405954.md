---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7e668344c3405954c8c850c93ae8a196f68ba3a8ddfe41a199b8c52795387f24
symbol: engine:Inno.Core.Settings:M:Inno.Core.Settings.ProjectSettingsExecutionContext.EnterScope(Inno.Core.Settings.IProjectSettingsLookup)
title: ProjectSettingsExecutionContext.EnterScope
kind: api
owners:
- Inno.Core.Settings
apiSurface: source-clr
sourceFingerprint: b9ee7d8c7bad51e2d69c389740f33246bd98528d1aac0275398eb9fe211da9b8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `settings`:** The host-owned settings lookup to expose to script-facing operations.

## Returns

A strict last-in-first-out execution scope owned by the caller.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `settings` is `null`.

**Exception `T:System.ObjectDisposedException`:** The supplied project has closed.

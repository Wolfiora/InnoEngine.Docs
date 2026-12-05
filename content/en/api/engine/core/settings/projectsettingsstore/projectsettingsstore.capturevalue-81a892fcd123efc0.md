---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.81a892fcd123efc0eec90d744eb3d111c3feec5241b93b408f9db92a0ea8e283
symbol: engine:Inno.Core.Settings:M:Inno.Core.Settings.ProjectSettingsStore.CaptureValue(Inno.Core.Settings.ProjectSettingID,Inno.Core.Serialization.ISerializable)
title: ProjectSettingsStore.CaptureValue
kind: api
owners:
- Inno.Core.Settings
apiSurface: source-clr
sourceFingerprint: c06af36704e3b9f21f7dd6e5db0eb88498bdfe260459744f39b819f9e5e1aa23
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The current setting protocol identity.

**Parameter `value`:** A detached value of the active definition's exact type; it remains owned by the caller.

## Returns

Caller-owned complete property bytes. Pair them with ownerID and revision when staging an update.

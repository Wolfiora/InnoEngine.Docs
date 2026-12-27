---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b6d2bca9dffcfadc748a03dd83f9610e72523de9a3d2a7df61eba7ca48644f0d
symbol: engine:Inno.Core.Logging:M:Inno.Core.Logging.LogRouter.RegisterSink(Inno.Core.Logging.ILogSink)
title: LogRouter.RegisterSink
kind: api
owners:
- Inno.Core.Logging
apiSurface: source-clr
sourceFingerprint: 07da2f89da769db813d36b0dc15974c27c9d63c643d9eb3d96d67583958919a5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sink`:** The sink to register exactly once.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `sink` is null.

**Exception `T:System.ObjectDisposedException`:** Thrown after this router has been disposed.

**Exception `T:System.InvalidOperationException`:** This sink is already registered with the router.

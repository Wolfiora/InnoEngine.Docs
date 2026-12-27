---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.82c5c2d62fe354b2e0983adef126a9bafd97960436f69c59f47e6f9e6c3f0ac1
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.BuildCacheOwnerCatalog.Register(System.String,System.String,System.String,Inno.Build.Toolchains.BuildCacheArtifactRole,System.Threading.CancellationToken)
title: BuildCacheOwnerCatalog.Register
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: 3058b5bcd75cb98df5edd85561124b3c78b71a772ca5364e3a453eb0e2012aa7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `engineRoot`:** The absolute checkout owning the registration.

**Parameter `directory`:** The exact publisher root beneath the checkout.

**Parameter `id`:** The distribution's unique owner identity.

**Parameter `role`:** The publisher's actual artifact lifetime.

**Parameter `cancellationToken`:** Cancels before registration commits.

## Exceptions

**Exception `T:System.IO.IOException`:** A registration crosses a link or ownership boundary.

**Exception `T:System.IO.InvalidDataException`:** An existing root has a different registration.

**Exception `T:System.OperationCanceledException`:** Cancellation precedes commit.

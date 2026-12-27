---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1aa37016aee8035abb9501315a4ace970699b1e4f69c1814c962b6c93a7e85c4
symbol: engine:Inno.Editor.Interactive:M:Inno.Editor.Interactive.EditorApplication.RunAsync(Inno.Editor.Interactive.EditorLaunchOptions,System.Threading.CancellationToken)
title: EditorApplication.RunAsync
kind: api
owners:
- Inno.Editor.Interactive
apiSurface: source-clr
sourceFingerprint: 0e065de63eb9ba3215e82a12eb7649e316f1f621485cc0031e8aa99f129a80b2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** Borrowed catalogs, factories and product configuration; created resources transfer to the host.

**Parameter `cancellationToken`:** Cancels before creation or requests orderly owner-thread shutdown.

## Returns

Zero after orderly completion; startup, execution and retirement failures propagate.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Options or a required dependency is null.

**Exception `T:System.ArgumentException`:** A required location or product selection is invalid.

**Exception `T:System.NotSupportedException`:** A selected backend lacks its matching runtime or authoring provider.

**Exception `T:System.OperationCanceledException`:** Startup or execution was canceled after resource retirement.

**Exception `T:System.InvalidOperationException`:** Product startup or resource retirement fails.

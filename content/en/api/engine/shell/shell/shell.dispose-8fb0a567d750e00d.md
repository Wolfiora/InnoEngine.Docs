---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8fb0a567d750e00db5f6cfabaf04d2a412ca9e2ed9480a1b478229c6cb7fba6a
symbol: engine:Inno.Shell:M:Inno.Shell.Shell.Dispose
title: Shell.Dispose
kind: api
owners:
- Inno.Shell
apiSurface: source-clr
sourceFingerprint: 70a43850196ac398cc913388e985cba178579c4c6272be3311d0fbd05f34b904
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Exceptions

**Exception `T:System.InvalidOperationException`:** Initialization or retirement is already in progress.

**Exception `T:System.AggregateException`:** Cleanup failed and process ownership is retained.

## Remarks

A stopped Shell still owns the process. Only successful retirement admits the next Shell.

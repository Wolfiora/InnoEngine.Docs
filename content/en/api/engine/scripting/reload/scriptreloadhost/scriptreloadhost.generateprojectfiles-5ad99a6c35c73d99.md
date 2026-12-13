---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ad99a6c35c73d998ad142d8600326276f67ad9a0c57246d6fbe72610dd42d45
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptReloadHost.GenerateProjectFiles(Inno.Scripting.Compiler.ScriptCompilationResult)
title: ScriptReloadHost.GenerateProjectFiles
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: e1c9dd8c109b94acb9aabfa647ca72a8e140a36ccd8b74e455046e49447c3c7d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `compilation`:** The successful compilation to project, or null for a standalone refresh of the current graph.

## Exceptions

**Exception `T:System.ArgumentException`:** The supplied result does not contain this host's authoring compilation inputs.

**Exception `T:System.ObjectDisposedException`:** Thrown after the manager has been disposed.

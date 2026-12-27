---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dba03129debb832babfea9eec20e47eeff5a8fc849bccd967987300b6088e91b
symbol: engine:Inno.Assets:M:Inno.Assets.AssetPath.WithCallerSource(System.String)
title: AssetPath.WithCallerSource
kind: api
owners:
- Inno.Assets
apiSurface: source-clr
sourceFingerprint: 787f2e0f9e2a2fdcae53faee49189baba92eb543e9e5a06ef893fd3300b24d45
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sourceFile`:** The compiler-supplied canonical Asset path of the calling source file; callers normally omit it.

## Returns

A mount-qualified path that follows the script from Project development into an installed Plugin.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The caller does not provide a canonical source location produced by the scripting compiler.

**Exception `T:System.ArgumentNullException`:** The local path or source location is null.

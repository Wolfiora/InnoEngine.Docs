---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.584ed15ed5ef30ce7df1dbf20c4e8955f406c5e88e755448a5d16bc8ab92156c
symbol: scripting:Inno.Assets:M:InnoEngine.Assets.AssetPath.WithCallerSource(System.String)
title: AssetPath.WithCallerSource
kind: api
owners:
- Inno.Assets
apiSurface: editor-script
sourceFingerprint: a65aa9456524d73c9ebf02d05cd4b21c98807545926e7c90da71d52c5fd4f07c
apiScope: Runtime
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

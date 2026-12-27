---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.42f7e310250bde7f96dff3a8d522f4e97a8c2dd5591fd3268f02ae272541642c
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.NativeStaticBuildDefinition.#ctor(System.String,System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.String,System.Collections.Generic.IEnumerable{System.String})
title: NativeStaticBuildDefinition.Constructor
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: 1887ff2c6ce6c5998fe83b98e577f16918bc44ad696db1196e14adfed47e0c01
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cmakeFile`:** The portable checkout-relative component definition.

**Parameter `inputPaths`:** The portable checkout-relative source and build dependencies.

**Parameter `logicalOutputs`:** The exact archive file names required after installation.

**Parameter `nativeSourceDirectory`:** The declared checkout-relative root used by the component's native CMake fragment, or null when no such fragment is consumed.

**Parameter `excludedDirectories`:** Checkout-relative subtrees that this component never consumes, including local build outputs.

## Exceptions

**Exception `T:System.ArgumentException`:** A path escapes its root or an archive name is invalid or duplicated.

**Exception `T:System.ArgumentNullException`:** A required collection is null.

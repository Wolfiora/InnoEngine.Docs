---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d721ee39df5f428cf73aaaa8fb88ae693657c911d25cb86d3e7253e8f94bdbf3
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptCompilationInputs.#ctor(System.String,System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.String)
title: ScriptCompilationInputs.Constructor
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 30e4bdafdda1dcaa734702074874f182906cc818d364aa22325a5828148dd0fd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sdkIdentity`:** The exact SDK identity that evaluated this contract.

**Parameter `frameworkReferences`:** Absolute framework assembly paths in SDK resolution order. The first occurrence of each path wins.

**Parameter `predefinedSymbols`:** Framework and configuration symbols produced by SDK target execution.

**Parameter `configurationIdentity`:** Content identity of the SDK selection and inherited package configuration.

## Exceptions

**Exception `T:System.ArgumentException`:** The identity, reference set or a reference path is invalid.

**Exception `T:System.ArgumentNullException`:** A collection is null.

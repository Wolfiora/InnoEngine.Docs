---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.46a2904c442edbdc199b38c49d5264d0a077594f114d1a3c7a38ff7a2744b8b2
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRuntimeDeploymentInputs.#ctor(System.String,System.String,System.String)
title: ScriptRuntimeDeploymentInputs.Constructor
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: b380a46b1673fa64fd3c5f5c5b30ae472b44dc4235f383a48e46fc63b4be0b37
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `referenceDirectory`:** The selected Player's absolute runtime reference directory.

**Parameter `generatorDirectory`:** The selected Player's absolute registration analyzer directory.

**Parameter `runtimeIdentifier`:** The selected Player's runtime identifier. Omit it when targeting the current host.

## Exceptions

**Exception `T:System.ArgumentException`:** A directory is empty or is not absolute.

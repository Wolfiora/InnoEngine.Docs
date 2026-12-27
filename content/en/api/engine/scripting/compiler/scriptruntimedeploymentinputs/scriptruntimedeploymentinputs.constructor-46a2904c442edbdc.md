---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.46a2904c442edbdc199b38c49d5264d0a077594f114d1a3c7a38ff7a2744b8b2
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRuntimeDeploymentInputs.#ctor(System.String,System.String,System.String)
title: ScriptRuntimeDeploymentInputs.Constructor
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 2de56da1abc04c7db0c88ef98028e7f6bc78d602dbc94449297483194cd5e891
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

**Exception `T:System.ArgumentException`:** A directory is empty or relative, or the supplied runtime identifier contains invalid characters.

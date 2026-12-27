---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.75de986bddd88743882edd081e9b90f2d39b7b4812ccd99c02e4063260e76356
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.NativeBuildRecipe.CreateForComponent(Inno.Build.Toolchains.NativeBuildContext,Inno.Build.Toolchains.NativeComponentDescriptor,System.String,System.String,System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String})
title: NativeBuildRecipe.CreateForComponent
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: 164d71ed219166340a1ddbea4f938112fc1e8a0e8fc5a6eb03592d1e2e413b7b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The operation's checkout and previously selected host tools.

**Parameter `owner`:** The component project whose implementation participates in recipe identity.

**Parameter `component`:** The native component artifact segment.

**Parameter `targetID`:** The selected target ABI.

**Parameter `inputPaths`:** All handwritten native sources, component tools and build definitions. Selected managed bindings and generated bridges are attached by the publisher.

**Parameter `declarations`:** Ordered component arguments and generation identities.

**Parameter `implementationPaths`:** The complete explicit implementation inputs used by this component, excluding unrelated product code.

**Parameter `sourceExclusions`:** Checkout-relative directory exclusions for composite recipes. Single components use their own source declaration.

## Returns

The frozen component declaration, without generating bindings or reading generated output. Unrelated build and Editor implementation assemblies do not affect it.

## Exceptions

**Exception `T:System.IO.FileNotFoundException`:** A required executor or component project is absent from the checkout.

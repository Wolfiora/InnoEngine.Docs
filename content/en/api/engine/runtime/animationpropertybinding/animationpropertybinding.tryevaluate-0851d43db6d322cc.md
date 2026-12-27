---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0851d43db6d322cc983878fc538bc08d25911ddb139118110ab7a701fd51f35a
symbol: engine:Inno.Runtime:M:Inno.Runtime.AnimationPropertyBinding.TryEvaluate(Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver,System.Type,Inno.Animation.AnimationExtensionSegment,System.Object@)
title: AnimationPropertyBinding.TryEvaluate
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: b8683149435f81cb894ad9eadc598204b09b605f3dcc69f8ce9e58b2c66510f7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** The active generation that supplies transition providers.

**Parameter `serialization`:** The serialization owner for this generation.

**Parameter `assets`:** The reference resolver belonging to the receiving world, if any.

**Parameter `valueType`:** The exact declared property or channel value type previously resolved for this binding.

**Parameter `segment`:** The borrowed key interval to evaluate.

**Parameter `value`:** Receives the decoded property value.

## Returns

True when the interval has a value for this serialized property schema.

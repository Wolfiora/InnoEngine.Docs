---
uid: api.directory.scripting.editor._projects.assets.pipeline
title: "Pipeline"
kind: landing
owners: []
---

# Pipeline

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AssetArtifactWriter](../../../assetartifactwriter/index.md) | Collects immutable named outputs for an aggregate asset build. |
| [AssetBuildContext&lt;TDefinition&gt;](../../../assetbuildcontext/index.md) | Provides a stable input snapshot to an aggregate asset build. |
| [AssetBuildProcessor](../../../assetbuildprocessor-40d2ea3a7825/index.md) | Defines an automatically discovered aggregate asset build processor. |
| [AssetBuildProcessor&lt;TDefinition&gt;](../../../assetbuildprocessor-69abc5b0fed4/index.md) | Provides a strongly typed aggregate asset build processor. |
| [AssetBuildProcessorAttribute](../../../assetbuildprocessorattribute/index.md) | Declares the immutable cache protocol identity of an automatically discovered asset build processor. |
| [AssetChildContext](../../../assetchildcontext/index.md) | Provides read-only inputs for one contribution to a primary import. |
| [AssetChildContributor](../../../assetchildcontributor-beaa48df04f8/index.md) | Contributes independently addressable children to an asset imported by another producer. |
| [AssetChildContributor&lt;TParent&gt;](../../../assetchildcontributor-45aa4d1541f0/index.md) | Contributes child assets to imports whose primary type implements the specified asset type. |
| [AssetChildContributorAttribute](../../../assetchildcontributorattribute/index.md) | Registers an automatically discovered child contributor under a stable producer identity. |
| [AssetChildInfo](../../../assetchildinfo/index.md) | Describes a published child asset attached to a source without treating the child as a file. |
| [AssetChildPresentation](../../../assetchildpresentation/index.md) | Describes how an imported child is presented without affecting its identity or type. |
| [AssetDeploymentScope](../../../assetdeploymentscope/index.md) | Defines whether an imported asset participates in deployed runtime content. |
| [AssetExportContext](../../../assetexportcontext/index.md) | Provides generation-bound services for one editable asset source export. |
| [AssetFileEntry](../../../assetfileentry/index.md) | One node in the asset source filesystem index. |
| [AssetImportContext](../../../assetimportcontext/index.md) | Collects source data and dependency declarations for one import operation. |
| [AssetImporter](../../../assetimporter-3cf4acdb7e24/index.md) | Defines metadata shared by automatically discovered asset importers. |
| [AssetImporter&lt;TAsset&gt;](../../../assetimporter-b3a203a02f47/index.md) | Provides the strongly typed implementation base for an asset importer. |
| [AssetImporterAttribute](../../../assetimporterattribute/index.md) | Declares the immutable protocol identity of an automatically discovered asset importer. |
| [AssetImportExtensionUnavailableException](../../../assetimportextensionunavailableexception/index.md) | Reports a required authoring extension absent from the current generation. |
| [AssetImportSettingsSnapshot](../../../assetimportsettingssnapshot/index.md) | Provides a detached settings value and an optimistic concurrency token for its source sidecar. |
| [AssetImportWriter&lt;TAsset&gt;](../../../assetimportwriter/index.md) | Collects the complete candidate output of one source import. |
| [AssetSerializationServices](../../../assetserializationservices/index.md) | Provides generation-bound structured serialization without exposing host registries to importer extensions. |
| [AssetSourceSnapshot](../../../assetsourcesnapshot/index.md) | Contains detached authoring bytes and conflict-detection state. |
| [EditorAssets](../../../editorassets/index.md) | Provides Editor-script asset mutations through the authoring pipeline bound by the current host. |
| [IAssetChildWriter](../../../iassetchildwriter/index.md) | Stages independently addressable children in one producer&#39;s import candidate. |
| [NativeAssetSourceSerialization](../../../nativeassetsourceserialization/index.md) | Imports and exports editable asset source state through the common native serializer. |


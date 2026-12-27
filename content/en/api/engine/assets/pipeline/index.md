---
uid: api.directory.engine.assets.pipeline
title: "Pipeline"
kind: landing
owners: []
---

# Pipeline

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AssetArtifactWriter](assetartifactwriter/index.md) | Collects immutable named outputs for an aggregate asset build. |
| [AssetBuildContext&lt;TDefinition&gt;](assetbuildcontext/index.md) | Provides a stable input snapshot to an aggregate asset build. |
| [AssetBuildProcessor](assetbuildprocessor-664fe76ab091/index.md) | Defines an automatically discovered aggregate asset build processor. |
| [AssetBuildProcessor&lt;TDefinition&gt;](assetbuildprocessor-c95d221fcd2d/index.md) | Provides a strongly typed aggregate asset build processor. |
| [AssetBuildProcessorAttribute](assetbuildprocessorattribute/index.md) | Declares the immutable cache protocol identity of an automatically discovered asset build processor. |
| [AssetCacheOptions](assetcacheoptions/index.md) | Controls cleanup of rebuildable asset database data. |
| [AssetCatalogCandidate](assetcatalogcandidate/index.md) | Owns the isolated catalog storage used to validate one candidate Asset Pipeline generation. |
| [AssetChangedEvent](assetchangedevent/index.md) | Batched file-system change event for asset source files. |
| [AssetChildContext](assetchildcontext/index.md) | Provides read-only inputs for one contribution to a primary import. |
| [AssetChildContributor](assetchildcontributor-5ebf2ee40a63/index.md) | Contributes independently addressable children to an asset imported by another producer. |
| [AssetChildContributor&lt;TParent&gt;](assetchildcontributor-5def75488d4f/index.md) | Contributes child assets to imports whose primary type implements the specified asset type. |
| [AssetChildContributorAttribute](assetchildcontributorattribute/index.md) | Registers an automatically discovered child contributor under a stable producer identity. |
| [AssetChildInfo](assetchildinfo/index.md) | Describes a published child asset attached to a source without treating the child as a file. |
| [AssetChildPresentation](assetchildpresentation/index.md) | Describes how an imported child is presented without affecting its identity or type. |
| [AssetCommand](assetcommand/index.md) | Describes an operation exposed by a custom asset editor. |
| [AssetCommandParameter](assetcommandparameter/index.md) | Describes one required command argument conveyed as invariant text. |
| [AssetCommandResult](assetcommandresult/index.md) | Contains the result of a detached asset operation. |
| [AssetDeploymentScope](assetdeploymentscope/index.md) | Defines whether an imported asset participates in deployed runtime content. |
| [AssetEditorAttribute](asseteditorattribute/index.md) | Associates an asset editor with an imported asset type. |
| [AssetEditorChoice](asseteditorchoice/index.md) | Describes one mounted asset without transferring its implementation type. |
| [AssetEditorFrame](asseteditorframe/index.md) | Binds a native draft and its reference choices to one isolated editing request. |
| [AssetEditorInput](asseteditorinput/index.md) | Describes one input to a control in the most recently rendered page. |
| [AssetEditorItem](asseteditoritem/index.md) | Describes a host-rendered field or a drawing primitive in logical pixels. |
| [AssetEditorPage](asseteditorpage/index.md) | Describes one revision of an isolated asset editor. |
| [AssetEditorPoint](asseteditorpoint/index.md) | Identifies one sample in a completed editing gesture. |
| [AssetEditorRequest](asseteditorrequest/index.md) | Carries immutable document input to its owning authoring worker. |
| [AssetExportContext](assetexportcontext/index.md) | Provides generation-bound services for one editable asset source export. |
| [AssetFileEntry](assetfileentry/index.md) | One node in the asset source filesystem index. |
| [AssetFileSystem](assetfilesystem/index.md) | Indexed asset source filesystem model backed by T:Inno.Assets.Pipeline.AssetWatcher. |
| [AssetImportContext](assetimportcontext/index.md) | Collects source data and dependency declarations for one import operation. |
| [AssetImporter](assetimporter-036da995f840/index.md) | Defines metadata shared by automatically discovered asset importers. |
| [AssetImporter&lt;TAsset&gt;](assetimporter-2a9d6c3a467c/index.md) | Provides the strongly typed implementation base for an asset importer. |
| [AssetImporterAttribute](assetimporterattribute/index.md) | Declares the immutable protocol identity of an automatically discovered asset importer. |
| [AssetImportExtensionUnavailableException](assetimportextensionunavailableexception/index.md) | Reports a required authoring extension absent from the current generation. |
| [AssetImportFailure](assetimportfailure/index.md) | Describes a writable-source import failure introduced after an earlier health snapshot. |
| [AssetImportHealthSnapshot](assetimporthealthsnapshot/index.md) | Represents an immutable observation of writable-source import failures at one point in time. |
| [AssetImportSettingsSnapshot](assetimportsettingssnapshot/index.md) | Provides a detached settings value and an optimistic concurrency token for its source sidecar. |
| [AssetImportWriter&lt;TAsset&gt;](assetimportwriter/index.md) | Collects the complete candidate output of one source import. |
| [AssetLink](assetlink/index.md) | A direct catalog edge captured without loading either asset. |
| [AssetLoader](assetloader/index.md) | Coordinates importing, persistent cataloging, canonical loading, reloading and collection for one source and artifact root pair. |
| [AssetPipeline](assetpipeline/index.md) | Provides the single application-level entry point for importing, loading, saving and collecting assets. |
| [AssetPipelineMode](assetpipelinemode/index.md) | Defines which side of the asset pipeline an T:Inno.Assets.Pipeline.AssetPipeline instance serves. |
| [AssetPipelineOptions](assetpipelineoptions/index.md) | Initialization options for T:Inno.Assets.Pipeline.AssetPipeline. |
| [AssetSample](assetsample/index.md) | Defines authoring sample directories and their installed Plugin behavior. |
| [AssetSampleImportTransaction](assetsampleimporttransaction/index.md) | Owns a cancellable sample clone, its pinned generation and its owner-thread publication. |
| [AssetSampleSourceRewriterAttribute](assetsamplesourcerewriterattribute/index.md) | Registers a source-language sample transformer through the reloadable type catalog. |
| [AssetSampleTransformContext](assetsampletransformcontext/index.md) | Gives a source-language extension access to a staged sample clone before serialized references are remapped. |
| [AssetScopeRules](assetscoperules/index.md) | Defines the shared filename and visibility rules for scoped assets. |
| [AssetSerializationServices](assetserializationservices/index.md) | Provides generation-bound structured serialization without exposing host registries to importer extensions. |
| [AssetSourceMount](assetsourcemount/index.md) | Maps one isolated asset source to a controlled physical root. |
| [AssetSourceMountTransaction](assetsourcemounttransaction/index.md) | Holds an isolated source-mount candidate that can be inspected before it atomically replaces the active Asset Database. |
| [AssetSourcePolicy](assetsourcepolicy/index.md) | Defines which physical entries are excluded from an asset source tree. |
| [AssetSourceSnapshot](assetsourcesnapshot/index.md) | Contains detached authoring bytes and conflict-detection state. |
| [AssetSourceStore](assetsourcestore/index.md) | Reads detached authoring bytes and saves them independently of successful import. |
| [AuthoringAssetProduct](authoringassetproduct/index.md) | Holds a worker-owned object and its named runtime outputs until serialization. |
| [AuthoringAssetScope](authoringassetscope/index.md) | Resolves detached assets for one isolated authoring operation. |
| [AuthoringAssetTemplate](authoringassettemplate/index.md) | Describes how the host can create an asset without loading the template assembly. |
| [AuthoringChild](authoringchild/index.md) | Contains an asset that stays in the worker until serialization. |
| [AuthoringChildResult](authoringchildresult/index.md) | Carries serialized child properties and presentation to the import transaction. |
| [AuthoringContributor](authoringcontributor/index.md) | Declares the asset types handled by one contributor. |
| [AuthoringDataField](authoringdatafield/index.md) | Describes a field by its closed value shape and reference identity. |
| [AuthoringDataType](authoringdatatype/index.md) | Declares a native data template without transferring its implementation type. |
| [AuthoringImportResult](authoringimportresult/index.md) | Carries one detached import candidate. |
| [EditorAssets](editorassets/index.md) | Provides Editor-script asset mutations through the authoring pipeline bound by the current host. |
| [EditorTargetDeclarations](editortargetdeclarations/index.md) | Validates one set of competing editor declarations before the generation creates any of their instances. |
| [ElementEditorAttribute](elementeditorattribute/index.md) | Associates an T:Inno.Assets.Pipeline.IElementEditor with one concrete scene element or project setting. Repeat on the same editor for additional targets. Each element can have only one custom editor. |
| [ElementEditorMode](elementeditormode/index.md) | Identifies the scene presented to an element property editor. |
| [ElementEditorProperty](elementeditorproperty/index.md) | Describes one field of the selected owner. Null JSON indicates an unavailable value. |
| [ElementPropertyEditorAttribute](elementpropertyeditorattribute/index.md) | Associates an T:Inno.Assets.Pipeline.IElementPropertyEditor with one concrete scene element. Repeat on the same editor for additional targets. Each element can have only one custom editor. |
| [IAssetChildWriter](iassetchildwriter/index.md) | Stages independently addressable children in one producer&#39;s import candidate. |
| [IAssetCommandProvider](iassetcommandprovider/index.md) | Optional operations of an isolated asset editor. The host validates replacements and owns undo and save. |
| [IAssetEditor](iasseteditor/index.md) | Edits a detached asset inside the authoring process. The host owns the document and its History. Declare each concrete target with T:Inno.Assets.Pipeline.AssetEditorAttribute. |
| [IAssetEditorSource](iasseteditorsource/index.md) | Routes generation-bound editing separately from the import workload. |
| [IAssetSampleSourceRewriter](iassetsamplesourcerewriter/index.md) | Rewrites a source language in a private sample clone before source assets are published. |
| [IAssetSourceSnapshot](iassetsourcesnapshot/index.md) | Provides read-only authoring source access for active or isolated candidate compilation. |
| [IAuthoringAssetImporter](iauthoringassetimporter/index.md) | Produces a typed asset and named artifacts inside an isolated authoring worker. |
| [IAuthoringAssetTemplate](iauthoringassettemplate/index.md) | Captures an editor creation template in the worker that owns its implementation. |
| [IAuthoringChildContributor](iauthoringchildcontributor/index.md) | Produces children for a declared parent asset type inside the worker. |
| [IAuthoringImportSource](iauthoringimportsource/index.md) | Routes detached source inputs to the worker owning this importer generation. |
| [IElementEditor](ielementeditor/index.md) | Presents a detached scene element or project setting without transferring worker types to the host. Declare each concrete target with T:Inno.Assets.Pipeline.ElementEditorAttribute. |
| [IElementPropertyEditor](ielementpropertyeditor/index.md) | Presents detached fields in Edit, Play and Pause. Only explicit interactions can propose replacements. The editor checks the proposal against the exact owner and captured values before applying it. Declare each concrete target with T:Inno.A… |
| [INativeAssetBaker](inativeassetbaker/index.md) | Opts a native importer into baking its declared source dependencies in the authoring worker. |
| [InspectorCanvas](inspectorcanvas/index.md) | Draws local shapes and handles using the same input and scaling rules as document canvases. |
| [InspectorContext](inspectorcontext/index.md) | Builds a custom Inspector for one input sample. Recreate the same controls with stable names on each call. The Editor owns gesture rollback, permission checks and publication to History. |
| [InspectorDrag](inspectordrag/index.md) | Cumulative pointer movement in canvas coordinates. |
| [InspectorProperty](inspectorproperty/index.md) | One captured field. Reads use the original value throughout a pointer gesture. |
| [NativeAssetImporter](nativeassetimporter-fc9f69f2881f/index.md) | Declares a source suffix that uses the native structured asset codec. |
| [NativeAssetImporter&lt;TAsset&gt;](nativeassetimporter-41fbfc8ca4e5/index.md) | Registers a native asset type with a protocol identifier declared by T:Inno.Assets.Pipeline.AssetImporterAttribute. |
| [NativeAssetSourceSerialization](nativeassetsourceserialization/index.md) | Imports and exports editable asset source state through the common native serializer. |
| [NativeDataField](nativedatafield/index.md) | Carries a detached value and its verified host contract. |
| [ScopedAssetLookup](scopedassetlookup/index.md) | Views a pipeline&#39;s canonical assets through one execution scope. |


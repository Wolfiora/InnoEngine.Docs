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
| [AssetChildInfo](../../../assetchildinfo/index.md) | Describes a published child asset attached to a source without treating the child as a file. |
| [AssetChildPresentation](../../../assetchildpresentation/index.md) | Describes how an imported child is presented without affecting its identity or type. |
| [AssetCommand](../../../assetcommand/index.md) | Describes an operation exposed by a custom asset editor. |
| [AssetCommandParameter](../../../assetcommandparameter/index.md) | Describes one required command argument conveyed as invariant text. |
| [AssetCommandResult](../../../assetcommandresult/index.md) | Contains the result of a detached asset operation. |
| [AssetDeploymentScope](../../../assetdeploymentscope/index.md) | Defines whether an imported asset participates in deployed runtime content. |
| [AssetEditorAttribute](../../../asseteditorattribute/index.md) | Associates an asset editor with an imported asset type. |
| [AssetEditorChoice](../../../asseteditorchoice/index.md) | Describes one mounted asset without transferring its implementation type. |
| [AssetEditorFrame](../../../asseteditorframe/index.md) | Binds a native draft and its reference choices to one isolated editing request. |
| [AssetEditorInput](../../../asseteditorinput/index.md) | Describes one input to a control in the most recently rendered page. |
| [AssetEditorItem](../../../asseteditoritem/index.md) | Describes a host-rendered field or a drawing primitive in logical pixels. |
| [AssetEditorPage](../../../asseteditorpage/index.md) | Describes one revision of an isolated asset editor. |
| [AssetEditorPoint](../../../asseteditorpoint/index.md) | Identifies one sample in a completed editing gesture. |
| [AssetImporterAttribute](../../../assetimporterattribute/index.md) | Declares the immutable protocol identity of an automatically discovered asset importer. |
| [AssetImportExtensionUnavailableException](../../../assetimportextensionunavailableexception/index.md) | Reports a required authoring extension absent from the current generation. |
| [AssetImportSettingsSnapshot](../../../assetimportsettingssnapshot/index.md) | Provides a detached settings value and an optimistic concurrency token for its source sidecar. |
| [AssetSerializationServices](../../../assetserializationservices/index.md) | Provides generation-bound structured serialization without exposing host registries to importer extensions. |
| [AssetSourceSnapshot](../../../assetsourcesnapshot/index.md) | Contains detached authoring bytes and conflict-detection state. |
| [AuthoringAssetProduct](../../../authoringassetproduct/index.md) | Holds a worker-owned object and its named runtime outputs until serialization. |
| [AuthoringChild](../../../authoringchild/index.md) | Contains an asset that stays in the worker until serialization. |
| [AuthoringContributor](../../../authoringcontributor/index.md) | Declares the asset types handled by one contributor. |
| [EditorAssets](../../../editorassets/index.md) | Provides Editor-script asset mutations through the authoring pipeline bound by the current host. |
| [ElementEditorAttribute](../../../elementeditorattribute/index.md) | Associates an T:InnoEditor.Assets.IElementEditor with one concrete scene element or project setting. Repeat on the same editor for additional targets. Each element can have only one custom editor. |
| [ElementEditorMode](../../../elementeditormode/index.md) | Identifies the scene presented to an element property editor. |
| [ElementPropertyEditorAttribute](../../../elementpropertyeditorattribute/index.md) | Associates an T:InnoEditor.Assets.IElementPropertyEditor with one concrete scene element. Repeat on the same editor for additional targets. Each element can have only one custom editor. |
| [IAssetCommandProvider](../../../iassetcommandprovider/index.md) | Optional operations of an isolated asset editor. The host validates replacements and owns undo and save. |
| [IAssetEditor](../../../iasseteditor/index.md) | Edits a detached asset inside the authoring process. The host owns the document and its History. Declare each concrete target with T:InnoEditor.Assets.AssetEditorAttribute. |
| [IAuthoringAssetImporter](../../../iauthoringassetimporter/index.md) | Produces a typed asset and named artifacts inside an isolated authoring worker. |
| [IAuthoringChildContributor](../../../iauthoringchildcontributor/index.md) | Produces children for a declared parent asset type inside the worker. |
| [IElementEditor](../../../ielementeditor/index.md) | Presents a detached scene element or project setting without transferring worker types to the host. Declare each concrete target with T:InnoEditor.Assets.ElementEditorAttribute. |
| [IElementPropertyEditor](../../../ielementpropertyeditor/index.md) | Presents detached fields in Edit, Play and Pause. Only explicit interactions can propose replacements. The editor checks the proposal against the exact owner and captured values before applying it. Declare each concrete target with T:InnoEd… |
| [INativeAssetBaker](../../../inativeassetbaker/index.md) | Opts a native importer into baking its declared source dependencies in the authoring worker. |
| [InspectorCanvas](../../../inspectorcanvas/index.md) | Draws local shapes and handles using the same input and scaling rules as document canvases. |
| [InspectorContext](../../../inspectorcontext/index.md) | Builds a custom Inspector for one input sample. Recreate the same controls with stable names on each call. The Editor owns gesture rollback, permission checks and publication to History. |
| [InspectorDrag](../../../inspectordrag/index.md) | Cumulative pointer movement in canvas coordinates. |
| [InspectorProperty](../../../inspectorproperty/index.md) | One captured field. Reads use the original value throughout a pointer gesture. |
| [NativeAssetImporter](../../../nativeassetimporter-3ca2511f9955/index.md) | Declares a source suffix that uses the native structured asset codec. |
| [NativeAssetImporter&lt;TAsset&gt;](../../../nativeassetimporter-4696c99a459e/index.md) | Registers a native asset type with a protocol identifier declared by T:InnoEditor.Assets.AssetImporterAttribute. |
| [NativeAssetSourceSerialization](../../../nativeassetsourceserialization/index.md) | Imports and exports editable asset source state through the common native serializer. |


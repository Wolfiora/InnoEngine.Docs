---
uid: api.directory.engine.editor.assets
title: "Assets"
kind: landing
owners: []
---

# Assets

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AssetActionIDs](assetactionids/index.md) | Defines stable asset authoring actions independent of browser presentation. |
| [AssetCreationContext](assetcreationcontext/index.md) | Provides source encoding services to one detached Asset creation template invocation. |
| [AssetCreationMenuAttribute](assetcreationmenuattribute/index.md) | Declares the source name, extension, and menu placement that cannot be inferred from an T:Inno.Assets.AssetObject type alone. |
| [AssetCreationRequest](assetcreationrequest/index.md) | Supplies an explicit asset destination and template without depending on browser navigation. |
| [AssetCreationTemplate](assetcreationtemplate-f18e701bd7f6/index.md) | Produces the detached initial value for one authorable native asset source. |
| [AssetCreationTemplate&lt;TAsset&gt;](assetcreationtemplate-a331d599ec6b/index.md) | Creates a default-constructed native source for an authorable asset type. |
| [AssetDraftAssignment](assetdraftassignment/index.md) | Describes one copied native source candidate and the exact open draft revision it may replace. |
| [AssetDraftDocuments&lt;TAsset&gt;](assetdraftdocuments/index.md) | Owns detached asset drafts with shared document, History, recovery and explicit-save semantics. |
| [AssetDraftDocuments&lt;TAsset&gt;.Draft](draft/index.md) | Contains neutral draft status; only the owning store can change it. |
| [AssetDraftEdit](assetdraftedit/index.md) | Carries an explicit set of source draft assignments to one feature-owned editing action. |
| [AssetEditingModule](asseteditingmodule/index.md) | Handles asset creation actions in the Editor file browser. |
| [AssetEditor](asseteditor/index.md) | Customizes editor interactions for one imported asset type. |
| [AssetEditorContext](asseteditorcontext/index.md) | Provides an immutable snapshot for an asset editor operation. |
| [AssetFallbackInspection](assetfallbackinspection/index.md) | Captures read-only asset information when no specialized inspector owns the selection. |
| [AssetImportSettingsEdits](assetimportsettingsedits/index.md) | Applies importer configuration through the common sidecar pipeline and stable-identity Editor history. |
| [AssetImportSettingsRequest](assetimportsettingsrequest/index.md) | Contains copied importer properties and the source sidecar fingerprint expected by an explicit asset action. |
| [AssetOperationValidation](assetoperationvalidation/index.md) | Describes whether an editor asset operation may proceed. |
| [AssetReferenceChoice](assetreferencechoice/index.md) | Describes a scoped candidate for an editor asset reference field. |
| [AssetSampleImportModule](assetsampleimportmodule/index.md) | Owns sample import validation, publication and rollback independently of its progress window. |
| [AssetSampleImportProgress](assetsampleimportprogress/index.md) | Contains one atomically captured sample import status. |
| [AssetTextDocuments](assettextdocuments/index.md) | Adapts an asset draft owner to the Editor&#39;s shared text editing contract. |
| [AssetTextDraftHistory](assettextdrafthistory/index.md) | Handles a source feature&#39;s text edit records through its shared asset draft store. |
| [DataAssetDocuments](dataassetdocuments/index.md) | Owns the default editor for native data assets and publishes detached Inspector values. |
| [DataAssetInspection](dataassetinspection/index.md) | Snapshot of one open native data asset. |
| [DataAssetProperty](dataassetproperty/index.md) | A serialized data asset field presented without borrowing its extension instance. |
| [DataAssetPropertyEdit](dataassetpropertyedit/index.md) | Requests one property replacement in an open native data asset. |
| [EditorModuleConfiguration](editormoduleconfiguration/index.md) | Reads and edits the serialized configuration of active Editor modules. |
| [EditorModulePropertyEdit](editormodulepropertyedit/index.md) | Replaces one serialized property on an active Editor module. |
| [InputBindingCapture](inputbindingcapture/index.md) | Owns one view&#39;s pending rebind target and describes overlapping bindings in the authored draft. |
| [InputBindingEdit](inputbindingedit/index.md) | Reassigns a stable input binding slot in one open native asset draft. |


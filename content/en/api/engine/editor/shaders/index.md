---
uid: api.directory.engine.editor.shaders
title: "Shaders"
kind: landing
owners: []
---

# Shaders

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorShaderDocuments](editorshaderdocuments/index.md) | Resolves template factories and preview providers in the generation that owns the shader extensions. |
| [MaterialActionIDs](materialactionids/index.md) | Identifies the Material feature&#39;s presentation-independent editing actions. |
| [MaterialDocuments](materialdocuments/index.md) | Owns Material authoring sessions; native source editing uses the shared asset draft lifecycle. |
| [ShaderActionIDs](shaderactionids/index.md) | Defines Shader source operations independent of canvas selection and presentation. |
| [ShaderChecks](shaderchecks/index.md) | Owns revision-bound shader checks and their optional preview surfaces on the editor thread. |
| [ShaderDocument](shaderdocument/index.md) | Borrows one active Shader document&#39;s identity and neutral persistence status on the workspace owner thread. |
| [ShaderDocuments](shaderdocuments/index.md) | Owns Shader source documents, recovery, port interpretation and shared History without a presentation or rendering device. |
| [ShaderDraftSnapshot](shaderdraftsnapshot/index.md) | Captures a Shader graph and its port diagnostics together for isolated inspection and editing. |
| [ShaderFunctionDocuments](shaderfunctiondocuments/index.md) | Registers ShaderSource text with the shared asset draft and document lifecycle. |
| [ShaderGraphDefinitions](shadergraphdefinitions/index.md) | Owns Shader definition registries and source interpretation independently of documents and presentation. |
| [ShaderGraphEdit](shadergraphedit/index.md) | Submits one copied graph candidate with its document, expected revision and user-visible operation name. |
| [ShaderGraphGroup](shadergraphgroup/index.md) | Stores a caller-owned Shader layout group in neutral graph metadata. |
| [ShaderGraphInspection](shadergraphinspection/index.md) | Contains provider-free Shader graph port and diagnostic snapshots; no collection can mutate the owning document. |
| [ShaderGraphLabels](shadergraphlabels/index.md) | Contains labels derived from the declared Shader interface, keyed by persistent graph identity. |
| [ShaderGraphPaste](shadergraphpaste/index.md) | Copies a neutral Shader graph fragment into an explicitly versioned destination. |
| [ShaderGraphSelection](shadergraphselection/index.md) | Identifies a versioned graph selection independently of a canvas. |
| [ShaderGraphSnapshot](shadergraphsnapshot/index.md) | Captures one Shader graph revision without borrowing its mutable graph owner. |
| [ShaderGraphView](shadergraphview/index.md) | Identifies a pass or one of its authored stages and the nodes visible in that scope. |
| [ShaderInspectionSelection](shaderinspectionselection/index.md) | Identifies a shader document and selected nodes without retaining a graph, extension object or delegate. |
| [ShaderNodeCreation](shadernodecreation/index.md) | Describes node creation without canvas selection, mouse position or borrowed graph objects. |
| [ShaderOutputCreation](shaderoutputcreation/index.md) | Supplies the document revision, identity, stage and position of a new explicit Shader output. |
| [ShaderParameterPresentation](shaderparameterpresentation/index.md) | Stores Editor-only parameter presentation by stable binding identity in the Shader&#39;s authoring graph. |
| [ShaderPreviewContext](shaderpreviewcontext/index.md) | Carries frame-only preview inputs; persistent provider state must retain stable values rather than this object. |
| [ShaderPreviewProvider](shaderpreviewprovider/index.md) | Builds domain-owned preview geometry and pass inputs without changing a scene or canonical asset. |
| [ShaderPreviewProviderAttribute](shaderpreviewproviderattribute/index.md) | Associates a reloadable preview implementation with one open Shader contract. |
| [ShaderPreviewProviders](shaderpreviewproviders/index.md) | Renders isolated Shader previews using the active generation&#39;s rendering contracts. |
| [ShaderRerouteCreation](shaderreroutecreation/index.md) | Inserts a typed reroute into an explicitly identified edge of a versioned Shader document. |


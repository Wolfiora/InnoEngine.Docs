---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a444e889fdc8616779783aa8b7ea6493ac9baf48103c45edb1430190b6a4e114
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.Request(System.Guid,System.UInt64,Inno.Rendering.Assets.RenderShaderArtifact)
title: EditorRenderingHostService.Request
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: 4568aab375ec1bae9f6b98583f2f2ad401abde9272e41ade889cdbc6aa993ac9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `documentID`:** The document id consumed by request; ownership remains with the caller unless explicitly stated otherwise.

**Parameter `revision`:** The revision consumed by request; ownership remains with the caller unless explicitly stated otherwise.

**Parameter `artifact`:** The resolved immutable artifact payload returned to the caller.

## Returns

The validated editor shader artifact validation snapshot that represents the completed operation.

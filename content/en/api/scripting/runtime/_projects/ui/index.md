---
uid: api.directory.scripting.runtime._projects.ui
title: "UI"
kind: landing
owners: []
---

# UI

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [IUIService](../../iuiservice/index.md) | Provides retained-mode documents and backend-neutral UI frames to scripts and rendering plugins. |
| [UI](../../ui/index.md) | Provides script-friendly retained-mode UI operations. |
| [UIClipRectangle](../../uicliprectangle/index.md) | Defines an integer clipping rectangle in UI surface coordinates. |
| [UIContextHandle](../../uicontexthandle/index.md) | Identifies one UI context owned by the active UI service generation. |
| [UIContextOptions](../../uicontextoptions/index.md) | Defines one independent UI layout and interaction surface. |
| [UIDocumentAsset](../../uidocumentasset/index.md) | Represents one imported, language-tagged UI document source. |
| [UIDocumentFontFace](../../uidocumentfontface/index.md) | Identifies one imported font face owned by a single UI document. |
| [UIDocumentFragment](../../uidocumentfragment/index.md) | Contains a language-tagged fragment for a backend-specific document mutation. |
| [UIDocumentHandle](../../uidocumenthandle/index.md) | Identifies one document owned by a UI context. |
| [UIDocumentLanguageID](../../uidocumentlanguageid/index.md) | Identifies a document source language independently from any UI backend implementation. |
| [UIDocumentSource](../../uidocumentsource/index.md) | Contains immutable text in one explicitly selected UI document language. |
| [UIDrawCommand](../../uidrawcommand/index.md) | Describes one draw of a previously published mesh. |
| [UIEvent](../../uievent/index.md) | Describes one queued document event after a context update. |
| [UIEventType](../../uieventtype/index.md) | Identifies one document event made visible to game code. |
| [UIExecutionContext](../../uiexecutioncontext/index.md) | Binds one UI service to the current asynchronous execution context. |
| [UIInputSnapshot](../../uiinputsnapshot/index.md) | Carries an immutable session frame and an explicit pointer mapping into a UI surface. The backend consumes snapshot.changes in delivery order; composition and devices remain readable without retaining platform buffers or plugin instances. |
| [UIMeshHandle](../../uimeshhandle/index.md) | Identifies one backend-owned immutable mesh generation. |
| [UIMeshUpdate](../../uimeshupdate/index.md) | Publishes one immutable mesh generation to a rendering plugin. |
| [UIRenderFrame](../../uirenderframe/index.md) | Contains incremental resource changes and ordered draw commands for one UI context. |
| [UITextureData](../../uitexturedata/index.md) | Contains immutable RGBA8 texture pixels addressable by a document source name. |
| [UITextureHandle](../../uitexturehandle/index.md) | Identifies one backend-owned immutable texture generation. |
| [UITextureUpdate](../../uitextureupdate/index.md) | Publishes one immutable premultiplied RGBA8 texture generation. |
| [UIVertex](../../uivertex/index.md) | Describes one vertex in backend-neutral UI draw geometry. |


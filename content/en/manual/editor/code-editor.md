---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.editor.code-editor
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Core
  - Inno.Editor.Assets
  - Inno.Editor.Avalonia

# Authoring metadata. Edit these fields and the text below.
title: Edit source files in the Code Editor
description: Open C#, shader source and UI document assets in the Editor, use completion and diagnostics, and preview a UI document.
aliases:
  - code editor
  - script editor
  - 代码编辑器
---
# Edit source files in the Code Editor

The Code Editor edits text assets of the project inside the Editor. It suits small changes next to the Scene you are working on. For larger work, open the same file in an external IDE from the panel. The panel is closed by default and docks in the center; open it from the panel menu under Authoring, or open a source asset.

## Open a source file

Open a source asset from the [File panel](files.md). The Editor opens the Code Editor and selects that document. The panel edits these asset types:

| Files | Language |
| --- | --- |
| `.cs` | C# |
| `.ishadersource` | ShaderSource |
| `.iuidocument`, `.rml` | UI Document |

The list at the top of the panel holds every open text document. A title followed by `*` has unsaved changes. Selecting another document keeps the others open.

## Edit, save and revert

| Command | Shortcut | Effect |
| --- | --- | --- |
| Save | Ctrl+S, or Cmd+S on macOS | Writes the document to its asset |
| Undo | Ctrl+Z or Cmd+Z | Undoes through the Editor History |
| Redo | Ctrl+Shift+Z, Cmd+Shift+Z or Ctrl+Y | Redoes through the Editor History |
| Reload | Toolbar button | Reverts the document to the saved asset |
| Open in External IDE | Context menu | Opens the file with the system's associated application |

Save, Undo, Redo and Open in External IDE are in the context menu of the text area. The shortcuts apply while the text area has keyboard focus.

Undo and Redo use the Editor History, not a separate text history, so they share one order with other Editor edits. A read-only document cannot be edited, saved or reloaded.

**Open in External IDE** opens the source file. If no application is associated with the file type, the Editor opens the containing folder and reports that in the status line.

The status line shows `Saved`, `Unsaved` or `Read-only`, the language name and any message from the document or the language. The slider at the right changes the font size from 9 to 28.

## Use completion and symbol information

Completion opens after you type an identifier character or a period and pause for 180 milliseconds. You can also request it with **Complete** or Ctrl+Space. Tab accepts the selected item and Escape closes the list.

Hold the pointer over a symbol to see its description. Diagnostics from the language are marked in the text.

Languages that provide semantic analysis, such as C#, analyze the text after you stop typing. The wait is the Editor setting `Editor/Code Editor/Analysis Delay (ms)`. Its default is 400 and its maximum is 3000. A file whose language has no provider is shown as Plain Text without completion.

## Preview a UI document

**Preview UI** appears when the open document is a UI document that the built-in UI source provider serves. It renders the current text, including unsaved edits, to an image of 640 by 360 logical pixels below the text. Diagnostics are listed above the image as `line:column code message`. The preview closes when you select another document.

The preview is a still image of the document alone. It does not run scripts or bind data; see [Display and update a UI document](../ui/use-documents.md) for runtime behavior.

## Related tasks

- [Change Editor and project settings](settings.md)
- [Author an RmlUi document](../ui/author-rml.md)

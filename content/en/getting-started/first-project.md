---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: getting-started.project
kind: tutorial

# Authoring metadata. Edit these fields and the text below.
title: Open your first project
description: Choose a project directory and understand what the first Editor session creates.
---
# Open your first project

Keep your game project separate from the engine checkout. Pass its absolute path when launching the Editor, or start the Editor without a path and pick the project in the launcher.

```sh
dotnet run --project entry/InnoEngine.Editor/InnoEngine.Editor.csproj -- /absolute/MyGame
```

Use an absolute path appropriate to your host. Opening a directory opens that location; it does not imply that the engine creates scene, asset, or script templates.

## Pick a project in the launcher

Started without a project path, the Editor shows a launcher that lists the projects you opened before, most recent first. A path on the command line skips the launcher.

| Task | How |
| --- | --- |
| Open a listed project | Double-click it, or select it and press Enter |
| Open another directory | Select **Open** and choose the project directory |
| Filter the list | Type in the search box; it matches any part of the project path |
| Remove an entry | Select it and press Delete or Backspace, or use the remove button on its row |
| Leave without opening | Press Escape or close the window; Escape first clears a search |

An entry whose directory no longer exists is marked `(missing)` and cannot be opened. Removing an entry only removes it from the list; it does not delete the project.

The list keeps the 32 most recent projects for the current user account.

## Establish a useful first workflow

1. Open the project through the normal Editor entry.
2. Inspect the [Console](../manual/editor/console.md) for current diagnostics.
3. Create content through the owning feature's workflow.
4. Select the scene and runtime content required for your intended execution.
5. Resolve compilation/import failures before proceeding to publishing.

Build support artifacts and publishing targets are separate from opening the desktop Editor. Review [platforms and products](../platforms/index.md) before preparing a distributable Player.

## Keep identity and recovery intact

A compilation failure should leave diagnostics. An unresolved reference should preserve its identity and recovery data. Neither condition should be hidden by clearing IDs, deleting project state, or indiscriminately removing caches.

Read [identity and Missing states](../manual/identity-and-missing.md) for the distinction between unresolved content and deletion.

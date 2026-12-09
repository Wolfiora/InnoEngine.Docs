---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-interactive
symbol: project:Inno.Editor.Interactive
title: Inno.Editor.Interactive
kind: project
owners:
- Inno.Editor.Interactive
sourceFingerprint: f88bfc58a97e001277edb7e22d3483b56117b1ef1a4d3826171cf26f0b18217f
contracts: []
outdatedFor: 824df323c3ee999dc59d295368dd4f8995242f108bf23afe0638c4eb5a2d2a79

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Explicit Editor product composition, preflight, default layout and complete host retirement.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Editor.Interactive
---
# Inno.Editor.Interactive

Explicit Editor product composition, preflight, default layout and complete host retirement.

Read the linked task or ownership explanation before using the exact API below.

## Compose through the public entry

[Compose and retire an Editor host](../../extending/editor-host.md) describes explicit launch options, pre-cancellation, configuration validation, product dependency ownership and lifecycle smoke limits. EditorApplication.RunAsync is the entry; EditorHost remains private. Hosting does not select a default platform/backend or standard distribution.

The shared EditorProduct.props owns built-in features/panels/presentation closure, including attribute-discovered extensions. Platform products import it. Hosting references cannot be replaced with runtime directory scanning or artificial type anchors.

## Preserve user state and ownership

The embedded default layout initializes only projects without an existing editor.ini. It is a dock layout, not another workspace or a container for transient selection/history/modal state. Borrowed catalogs/configuration remain caller-owned; factory-created engine/session/device/task/callback resources transfer to the host.

Shutdown drains tasks, unregisters callbacks, saves state/layout and retires resources before windows/Native owners. A product-resource log alone does not certify full device disposal or process exit. Exceptions and Pending/Faulted retirement remain visible.

## Executable usage

Supply existing live dependencies on the declared API surface. Compiling the example does not initialize a product or certify a physical device.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Inno.Editor.Interactive;

static Task<int> Run(EditorLaunchOptions options, CancellationToken cancellation)
{
    return EditorApplication.RunAsync(options, cancellation);
}
```

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/composition/editor/Inno.Editor.Interactive/Inno.Editor.Interactive.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/interactive/index.md) preserve captured declarations and source XML.

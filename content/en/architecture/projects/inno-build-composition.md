---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-build-composition
symbol: project:Inno.Build.Composition
title: Inno.Build.Composition
kind: project
owners:
- Inno.Build.Composition
sourceFingerprint: f6e8ab024fc67721a6e5da349eb37887a221268bc702d44db40d0793b6f11411
contracts: []
outdatedFor: e5c39487aa33bbf227581a30202ad79fadfdc748c02a4d95453fa8ff5f06ac74

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Explicit platform, content and deployment contributions for an owned build pipeline.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Build.Composition
---
# Inno.Build.Composition

Explicit platform, content and deployment contributions for an owned build pipeline.

Start with [distribution composition](../../extending/build-distribution.md) and [Support Pack preparation](../../contributing/support-packs.md).

## Compose a distribution

[Compose a build distribution](../../extending/build-distribution.md) explains the actual registration sequence, host/tool/game targets and authoring lifetimes. This library defines neutral contracts; the standard distribution owns built-in registration. The interactive Editor receives the selected distribution through `EditorLaunchOptions.distribution`.

BuildDistribution freezes platform/game/deployment contributions, rejects duplicate or mismatched identities and does not discover SDKs while registering. TryResolveNativeToolchain queries only a matching registered target; an absent registration does not hide a failure from a present provider. ResolveNativeProduct selects the declared product closure before SDK resolution or staging.

## Borrowing and lifecycle

BuildPipelineFactory receives current authoring services and the frozen distribution. It does not own those services; each Pipeline transaction owns its own work and sources own preparation tasks. Context supplies the neutral INativeBindingGenerator. CreateBindings outputs borrow current Assets/Serialization/TypeCatalog and cannot be retained across Session retirement.

Factories and layout delegates contain immutable configuration rather than live collectible-generation objects. Unsupported host/target combinations fail explicitly, and pre-commit cancellation preserves old output.

## Host usage

Supply existing live dependencies. This example checks the host contract; it does not initialize a complete product or certify a physical device.

```csharp
using System.Collections.Generic;
using Inno.Build.Composition;
using Inno.Build.Managed;

static BuildDistribution Compose(
    IReadOnlyList<GameBuildContribution> contributions,
    IReadOnlyList<IManagedDeploymentCompiler> deployments
) {
    return new BuildDistribution(contributions, deployments);
}
```

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/build/composition/Inno.Build.Composition/Inno.Build.Composition.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

## API reference

[Browse types and members](../../api/engine/build/composition/index.md).

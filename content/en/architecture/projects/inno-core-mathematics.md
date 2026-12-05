---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-core-mathematics
symbol: project:Inno.Core.Mathematics
title: Inno.Core.Mathematics
kind: project
owners:
- Inno.Core.Mathematics
sourceFingerprint: 7ebfdff797fc0d5ea77958d251e9f0c9eb7dff53ddedc30f05af2c83eff277b6
contracts: []
outdatedFor: 4e22e9a22323ee4d7935e3a4f6a8068b59305bea6559b58e173edaaeb7a3565e

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Engine vector, matrix, quaternion, rectangle and color values with explicit numeric and interoperability conventions.
outdated: false
---
# Inno.Core.Mathematics

This project provides mutable float/integer vectors, quaternions, 4×4 matrices, rectangles, colors and scalar/SIMD helpers. It supplies numeric operations without choosing scene ownership, a graphics backend or a color-management policy.

Start with [transforming positions, directions and colors](../../manual/math/transform-values.md) for a task-oriented explanation of multiplication, upload, projection and packing.

## Numeric and layout contract

Matrices multiply column vectors; `A * B` applies B first. Translation occupies the last column. Default look-at/perspective factories are left-handed; `RH` variants are explicit. System.Numerics matrix conversions preserve element placement, not transform convention. Use explicit column-major export when the backend requires it.

Position transformation does not divide by homogeneous W. `TransformNormal` omits translation but does not compute inverse transpose or normalize. `ProjectToVector3` leaves XYZ unchanged for zero W. Quaternion units default to radians; preserve the selected XYZ/ZYX convention and do not assume Euler uniqueness.

Float equality can use tolerance while hashes use raw components; do not assume approximate-equal values form valid hash keys. Integer casts do not define a domain rounding policy. Interpolation clamping differs by API: Vector2/scalar Lerp allows extrapolation, while Vector3/Vector4/Vector4Int Lerp clamps.

Small-scale decomposition returns false, and near-singular inversion returns identity rather than a success indicator. Validate finite inputs and expected TRS/affine structure. Rectangle point containment excludes the maximum boundary. Numeric structs do not enforce all domain invariants through public field writes.

Color construction clamps channels, but byte conversion assumes already normalized finite fields. `ToUInt32ARGB` currently produces numeric `0xAABBGGRR`; it does not perform color-space or alpha-convention conversion. SIMD acceleration is an implementation choice, not a new ownership or precision contract.

The Runtime script export declarations select the main math types under `InnoEngine.Mathematics`; the lower-level `SimdMath` helper is an internal implementation detail, not a public API. This CLR inventory is not a script compilation or platform execution certificate.

Construct a `RandomStream` with an explicit seed when a preview or test must reproduce a sequence. Keep the stream with its owner so another session cannot advance it.

## API reference

Browse the [exact types and member contracts](../../api/engine/core/mathematics/index.md) in the selected CLR surface. Each declaration links to its captured source and preserves its shared constraints.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Runtime script API](../../api/scripting/index.md)

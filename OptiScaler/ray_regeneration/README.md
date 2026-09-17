# OptiScaler Ray Regeneration 1.2 — implementation scaffold

This directory is reserved for the DX12 adapter. It is deliberately not compiled yet: the exact public SDK declarations and loader contract must be pinned before adding ABI-sensitive code.

When implementing it, add:

- `RayRegenerationFeature.h/.cpp`
- `RayRegenerationFeature_Dx12.h/.cpp`
- the corresponding Visual Studio project entries;
- the official SDK library/runtime to the build and packaging steps;
- capability checks and resource-state tracking;
- tests using a standalone DX12 sample.

Do not add downloaded DLLs or generated SDK headers to Git. Reference the approved FidelityFX SDK revision through a submodule or documented external dependency.

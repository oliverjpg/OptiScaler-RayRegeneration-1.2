# Ray Regeneration 1.2 integration notes

## Important distinction

Ray Regeneration 1.2 is a machine-learning ray-tracing denoiser. It cannot be enabled merely by replacing `amd_fidelityfx_upscaler_dx12.dll`, and it cannot be implemented as a post-process sharpen pass. It needs the signals expected by the SDK and must run at the correct point in the game's render graph.

## Required inputs

The adapter must receive, at minimum, the resources and metadata required by the exact pinned SDK revision:

- noisy ray-traced radiance / lighting signal;
- depth and motion vectors;
- surface normals and material or specular information where required;
- exposure and frame timing;
- render/display dimensions and jitter;
- optional specular- and ambient-occlusion signals;
- a valid DX12 command list and resource state transitions.

The exact structure names and resource identifiers must come from the checked-out AMD SDK headers. Do not copy declarations from an older Ray Regeneration 1.0/1.1 fork: 1.2 has API and integration changes.

## Compatibility policy

- **DX12:** first target.
- **Vulkan:** not enabled by the initial design.
- **GPU:** follow the SDK's actual capability checks; do not spoof support. RDNA generation support must be verified against the pinned SDK documentation and runtime.
- **Fallback:** if any required input is unavailable, skip the denoiser and leave the game's original path intact.

## Implementation checklist

- [ ] Pin upstream OptiScaler and FidelityFX SDK commits.
- [ ] Add the official Ray Regeneration 1.2 headers as a submodule/SDK dependency.
- [ ] Add a DX12 feature class and loader entry point.
- [ ] Add resource registration and state tracking.
- [ ] Add resize, reset, and shutdown paths.
- [ ] Add debug logging for missing inputs and rejected capability checks.
- [ ] Add a sample/test harness before game-specific hooks.
- [ ] Test AO-only, specular-only, combined, checkerboard, HDR, and dynamic-resolution cases.

## Why this is not marked complete yet

The public OptiScaler source and its existing FSR paths do not expose a generic ray-signal render-graph contract. Implementing this with guessed signatures would produce a DLL that may compile but corrupt GPU resources or silently produce invalid images. The scaffold therefore fails closed until the exact SDK revision and a supported integration point are available.

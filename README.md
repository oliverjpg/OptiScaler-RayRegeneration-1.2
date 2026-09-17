# OptiScaler Ray Regeneration 1.2

Experimental OptiScaler integration for AMD FSR Ray Regeneration 1.2.

> **Status: research scaffold — not a working game mod yet.**
>
> Ray Regeneration is a denoiser stage, not an upscaler. OptiScaler currently intercepts upscaler/frame-generation paths, so a safe implementation requires a render-graph integration that receives the game's ray-traced signals, motion vectors, depth, normals, and exposure. This repository intentionally does not ship AMD runtime binaries or claim compatibility until that path has been validated.

## Goals

- Track the FSR SDK 2.3 Ray Regeneration 1.2 API separately from the existing FSR upscaler path.
- Support DX12 first; Vulkan can follow after the resource and synchronization model is validated.
- Expose independent controls for specular and ambient-occlusion denoising.
- Preserve OptiScaler's existing upscaler and frame-generation behavior when Ray Regeneration is disabled.
- Keep AMD SDK code and redistributable binaries under their original license terms.

## Current baseline

This project is based on [optiscaler/OptiScaler](https://github.com/optiscaler/OptiScaler), which is GPL-3.0. The upstream project already uses the FidelityFX SDK as a submodule and has a DX12 FSR integration. The first implementation should be rebased against a pinned upstream commit rather than copying SDK binaries into this repository.

## Planned integration

1. Pin the upstream OptiScaler commit and FidelityFX SDK 2.3 revision.
2. Add a `RayRegenerationFeature` behind `OPTI_ENABLE_RAY_REGENERATION`.
3. Load the signed AMD Ray Regeneration DX12 component through the existing FFX loader path.
4. Map game resources and metadata without guessing formats or motion-vector conventions.
5. Add barriers, descriptor lifetime handling, resize/reset handling, and device-removal recovery.
6. Validate against a controlled DX12 sample before testing games.

See [`docs/RAY_REGENERATION_1_2.md`](docs/RAY_REGENERATION_1_2.md) and [`OptiScaler-RayRegeneration.ini`](OptiScaler-RayRegeneration.ini).

## Safety

Use only in offline/single-player games. DLL injection and graphics hooks can trigger anti-cheat systems. Do not use this project with online games.

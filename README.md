# Scarlett D3D12 Compatibility Runtime

An experimental Windows x64 Direct3D 12 compatibility layer, GFX10/RDNA2 shader translator, and HLE runtime written in Rust for research and benchmarking of console-architecture binaries on desktop GPUs.

> **Policy Notice:** This repository contains **zero** third-party game binaries, assets, textures, shaders, audio, or screenshots. Users must supply their own locally acquired runtime files.

## Key Capabilities

- **Direct3D 12 & Shader Translation:** Translates console GFX10/RDNA2 shaders to DXIL (Shader Model 6.6+ / Mesh Shaders) with persistent two-tier pipeline caching, GPU compute detiling (`VICTORY_GPU_DETILE=1`), and Wave32/Wave64 compatibility passes.
- **Memory & Streaming Management:** Configurable RAM/VRAM residency levels, guard-page write tracking, and pagefile commit protection (`memguard`) to prevent compilation deadlocks on 8 GB VRAM GPUs.
- **Upscaling & Frame Pacing:** Optional local integration with NVIDIA Streamline (DLSS Super Resolution) and AMD FidelityFX (FSR 3 Frame Generation 2x) when SDK binaries are supplied locally.
- **In-Game Overlay & Telemetry:** Built-in `F1` live settings menu, `F2` bottleneck advisor, and `F3` frame-time / VRAM / GPU busy stats panel.

## Requirements

- Windows 10 / 11 (64-bit)
- DirectX 12 Ultimate capable GPU (Shader Model 6.6+, Mesh Shaders)
- Rust toolchain (MSVC) to build from source

## Building from Source

```powershell
cargo build --release -p victory
```

The compiled runtime binary is output to `target\release\victory.exe`.

## Usage

Run via the included launcher script or directly with the target executable path:

```powershell
.\scripts\play-foxhound.ps1 -Exe 'C:\path\to\binary.exe' -Build release -Fast
```

Common options:
- `-SeriesS` — lighter memory/resolution profile (recommended for 8 GB VRAM GPUs)
- `-Res 1080to1440` — 1080p internal render upscaled to 1440p output
- `-Dlss balanced` / `performance` — DLSS Super Resolution mode (requires local Streamline DLLs)
- `-WarmUsed` — pre-compile previously seen pipelines into the cache before launching
- `-Preload` — compile all shaders and loading pipelines upfront

## License

See [LICENSE](LICENSE) for details.

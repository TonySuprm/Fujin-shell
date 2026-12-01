# FUJIN `[ 風神 // PRO IMAGE SUITE ]`

**Fujin** is a high-performance Windows desktop image processing studio built with **Tauri v2**, **Rust**, **React 19**, and **ONNX Runtime**. It combines lossless-perceptual Rust image compression, NextGen Real-ESRGAN 4K/8K AI super-resolution, and offline RMBG-1.4 neural background removal inside a unified dark-emerald cyber studio workspace.

---

## Core Capabilities

### 1. `01 // IMAGE COMPRESSOR` — 86–90% Lossless-Perceptual Crunch
Compress PNG, JPEG, and WebP assets locally via **Fujin Turbo Native** (`imagequant` adaptive palette quantization + `oxipng` extreme deflate) or **ImageResizer Cloud API**, with exact target KB sizing, percentage reduction sliders, full 8-bit alpha preservation, batch queue execution (`BATCH COMPRESS ALL`), and interactive split-slider inspection.

![Fujin Image Compression Demo](docs/media/fujin-compression.gif)

---

### 2. `02 // AI UPSCALER` — NextGen Real-ESRGAN 2K / 4K / 8K Super-Resolution
Reconstruct crisp high-resolution imagery using **`realesr-general-x4v3.onnx`** overlapping tiled inference (`128×128` tiles with `12px` padding to eliminate seam artifacts) alongside **Quantum Enhanced** / **Standard Neural** presets, detail reconstruction modes (`Exact`, `Harmonic`, `Creative`), file-size-optimized encoding, and Photiu Cloud fallback.

![Fujin AI Upscaling Demo](docs/media/fujin-upscale.gif)

---

### 3. `03 // BACKGROUND REMOVER` — Offline RMBG-1.4 Neural Segmentation
Isolate foreground subjects completely offline with **`briaai/RMBG-1.4`** (`1024×1024` quantized ONNX model) paired with anti-haze smoothstep alpha gating, connected-component speckle pruning, edge color decontamination, and strict `[0, 0, 0, 0]` transparent pixel zeroing — plus optional **BgEraser Cloud AI**, **PhotoRoom Cloud AI**, and studio/chroma-green keying modes.

![Fujin Background Removal Demo](docs/media/fujin-bg-removal.gif)

---

## Full Toolset Overview

| Module | Capabilities |
| :--- | :--- |
| **`01 // IMAGE COMPRESSOR`** | Target reduction `%` or exact `KB` limit, PNG/JPEG/WebP encoding, 8-bit alpha retention, batch compression |
| **`02 // AI UPSCALER`** | `2K / 4K / 8K` Real-ESRGAN ONNX tiled upscaling, alpha channel upsampling, batch upscaling |
| **`03 // BACKGROUND REMOVER`** | Local `RMBG-1.4` neural matting, `BgEraser` / `PhotoRoom` cloud modes, edge tolerance & feathering, batch cutout |
| **`04 // BATCH QUEUE`** | Multi-select queue management, one-click batch compress/upscale/cutout, ZIP archive export, `SAVE ALL DESTINATION` |
| **`05 // SOCIAL RESIZER`** | Social media canvas presets, exact pixel or percentage Lanczos3 resizing, aspect lock, batch resize |
| **`06 // IMAGE CROPPER`** | `1:1`, `16:9`, `4:3`, `9:16` presets, X/Y offset & pixel dimension controls, batch crop |
| **`07 // MATRIX TRANSFORM`** | Lossless `90° CW`, `90° CCW`, `180°` rotations and horizontal/vertical flips, batch transform |
| **`08 // COLOR PALETTE`** | Dominant 6-color HEX/RGB signature extraction with dominance percentages & one-click copy |

Every tool also includes **Fullscreen Split-Compare Lightbox (`PREVIEW FINAL IMAGE`)**, **Native Windows Photos launch (`OPEN IN PHOTOS`)**, and direct **Output Destination saving (`SAVE TO DESTINATION` / `SAVE ALL DESTINATION`)**.

---

## Architecture & Project Structure

```text
1.Fujin/
├── src-tauri/                  # Tauri v2 Rust backend (commands, native & cloud engines)
│   └── src/engine/             # Rust imagequant/oxipng/lanczos3 + Python ONNX bridges
├── ui/                         # React 19 + TypeScript + Tailwind CSS v4 + Vite frontend
├── models/                     # Local ONNX weights (realesr-general-x4v3.onnx, rmbg-1.4-quant.onnx)
├── nextgen_upscaler.py         # Real-ESRGAN 4x tiled ONNX inference script
├── nextgen_bg_remover.py       # RMBG-1.4 neural segmentation + anti-haze decontamination script
├── installer/                  # Native Rust installer & uninstaller (FujinSetup.exe)
└── docs/media/                 # Full HD (1920x1080) README demonstration GIFs
```

---

## Building from Source

### Prerequisites
- **Node.js** `20+` & **npm**
- **Rust toolchain** (`1.90+`, edition `2024`)
- **Python 3** with `onnxruntime`, `pillow`, `numpy`, and `opencv-python` (for local AI Upscale & RMBG-1.4)

### Development & Release Build
```powershell
# 1. Build the React frontend
cd ui
npm install
npm run build
cd ..

# 2. Run Rust backend tests & build release executable
cargo test --manifest-path src-tauri/Cargo.toml
cargo build --release --manifest-path src-tauri/Cargo.toml
Copy-Item -Force src-tauri/target/release/fujin.exe Fujin.exe

# 3. Build the standalone Windows Installer (FujinSetup.exe)
cargo test --manifest-path installer/Cargo.toml
cargo build --release --manifest-path installer/Cargo.toml
Copy-Item -Force installer/target/release/FujinSetup.exe FujinSetup.exe
```

<div align="center">

# 🎨 Krea 2 Turbo · 4K Illustration Workflow

**A low-VRAM multi-stage ComfyUI studio built to output crisp 4K on 8 GB GPUs**

![RTX 4060 8GB](https://img.shields.io/badge/8GB%20VRAM-~4.5%20GB%20Peak-0ea5e9?style=flat-square)
&nbsp;
![Auto 3x](https://img.shields.io/badge/Upscale-Auto%203x%20(4K)-16a34a?style=flat-square)
&nbsp;
![Empty Slots](https://img.shields.io/badge/LoRA-Zero%20Required-8b5cf6?style=flat-square)

**[简体中文](README.md)** · **[📥 Workflow JSON](07-Krea2-4K.json)** · **[📊 Benchmarks](BENCHMARK.md)** · **[🗺️ Canvas Map](assets/workflow-overview.png)** · **[🎨 LoRA Guide (CN)](lora搭配手册.md)**

</div>

<br/>

[![A traveler in a red scarf overlooking a coastal town and sailboats](assets/coast-preview.webp)](assets/coast-4k.png)

<p align="center"><sub>Krea 2 Turbo NVFP4 · Seed <code>5282026</code> · No LoRA · <a href="assets/coast-4k.png">Full 3840 × 2160 PNG</a> · <a href="assets/draft.png">Draft</a></sub></p>

<br/>

## ⚡ Why This Workflow

| Problem | How This Workflow Solves It |
| :--- | :--- |
| **8 GB GPUs OOM at 4K** | `1×` draft → `2×` refine → `3×` pixel upscale + **NVFP4 + 512 px tiled VAE + VRAM flushes** (~**4.5 GB** peak on RTX 4060) |
| **Drafting fills disk with junk** | All switches off = 8-step preview **without saving**; lock seed, then enable `5` to export |
| **Manual upscaler swaps break** | Built-in auto router picks `2×` when `3` is on and `4×` when off—always outputs **`3W × 3H`** |
| **Relight/detail edits pollute prompts** | Groups `2` (light) & `4` (texture) have **isolated extra prompts + LoRA slots** and side-by-side previews |
| **Missing-LoRA red nodes on import** | All 3 LoRA loaders ship empty—works out of the box with just the 5 base models |

<br/>

## 🔍 Same-Seed Comparison (100% Crops)

| ⚡ Direct · Group `5` (115s) | ⭐ Default · `3 + 5` (462s) | 💡 Relight · `2 + 3 + 5` (600s) |
| :---: | :---: | :---: |
| ![Direct portrait crop](assets/direct-face.png) | ![Default portrait crop](assets/new-face.png) | ![Relight portrait crop](assets/reference-face.png) |
| ![Direct rooftop crop](assets/direct-town.png) | ![Default rooftop crop](assets/new-town.png) | ![Relight rooftop crop](assets/reference-town.png) |

<br/>

| Goal | Panel `#1` Switches | Output |
| :--- | :---: | :--- |
| ⚡ Fast composition drafting | **All off** | 8-step preview only (no PNG written) |
| 🎯 Fastest 4K, strictest face match | **`5`** | Direct `3×` upscale & save |
| **⭐ Cleaner scenery & lines (Default)** | **`3 + 5`** | `2×` diffusion refine → `3×` save |
| 💡 Custom lighting / micro-texture | **`2` or `4`** | Add extra prompt in `#49` / `#51` or load LoRAs |

<details>
<summary>🗺️ Expand Canvas Map</summary>

<br/>

![Controls and previews above, optional passes below](assets/workflow-overview.png)

</details>

<br/>

## ⚙️ Setup & Quick Start

**1. Install 3 node packs & restart**: [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) · [Krea2_ComfyUI_Advanced](https://github.com/EricRollei/Krea2_ComfyUI_Advanced) (DeGrid) · [ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) (VRAM flush)

**2. Place 5 base models (under `ComfyUI/`)**:

| File | Directory | Source |
| :--- | :--- | :--- |
| `krea2_turbo_nvfp4.safetensors` | `models/diffusion_models/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) |
| `qwen_image_vae.safetensors` | `models/vae/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| `4x-AnimeSharp.pth` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/AnimeSharp/tree/main) |
| `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/2x-AnimeSharpV4/tree/main) |

**3. Run**: Drag [`07-Krea2-4K.json`](07-Krea2-4K.json) into ComfyUI → draft with all switches off → click **Use Last Queued Seed** → enable `3 + 5` to export `krea2_4k_final*.png` (set `#8` to `5282026` to reproduce the hero image).

<br/>

<sub>Full timings & memory profile in <a href="BENCHMARK.md">BENCHMARK.md</a> · Optional 59-LoRA guide in <a href="lora搭配手册.md">lora搭配手册.md</a> · No model weights distributed.</sub>

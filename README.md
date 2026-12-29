<div align="center">

# 🎨 Krea 2 Turbo · 4K 插画工作流

**8 GB 显存稳出 4K 的 ComfyUI 多阶段精修工作台**

![RTX 4060 8GB](https://img.shields.io/badge/8GB%20VRAM-~4.5%20GB%20Peak-0ea5e9?style=flat-square)
&nbsp;
![Auto 3x](https://img.shields.io/badge/Upscale-Auto%203x%20(4K)-16a34a?style=flat-square)
&nbsp;
![Empty Slots](https://img.shields.io/badge/LoRA-Zero%20Required-8b5cf6?style=flat-square)

**[English](README.en.md)** · **[📥 工作流 JSON](07-Krea2-4K.json)** · **[📖 参数与图解](工作流说明.md)** · **[🎨 59 款 LoRA 手册](lora搭配手册.md)** · **[📊 实测数据](BENCHMARK.md)**

</div>

<br/>

[![海风经过车站 · 4K 成片预览](assets/coast-preview.webp)](assets/coast-4k.png)

<p align="center"><sub>Krea 2 Turbo NVFP4 · 种子 <code>5282026</code> · 无 LoRA · <a href="assets/coast-4k.png">查看 3840 × 2160 原图</a> · <a href="assets/draft.png">查看初稿</a></sub></p>

<br/>

## ⚡ 为什么用这套工作流

| 痛点 | 本工作流的解决方式 |
| :--- | :--- |
| **8 GB 显存跑 4K 易爆（OOM）** | `1×` 草稿 → `2×` 精修 → `3×` 超分 + **NVFP4 + 512 分块 VAE + 自动清显存**，RTX 4060 实测峰值仅 **~4.5 GB** |
| **抽卡存满硬盘废图** | 开关全关 = 仅 8 步草稿预览**不落盘**；满意锁种后再开 `5` 导出 |
| **手动换超分模型易炸显存** | 内置自动路由：开 `3` 走 `2×`、关 `3` 切 `4×`，**始终稳出 `3W × 3H`** |
| **调光/补细节污染主提示词** | 闸口 `2`（光影）与 `4`（纹理）各有**独立附加词 + 独立 LoRA 槽**与前后对比窗 |
| **导入一堆缺 LoRA 红框** | 三个 LoRA 槽全留空，装好 5 个基础模型即可直接出图 |

<br/>

## 🔍 三种路线实测对比（100% 裁切）

| ⚡ 直接超分 · 仅开 `5`（115s） | ⭐ 默认精修 · 开 `3 + 5`（462s） | 💡 调光精修 · 开 `2 + 3 + 5`（600s） |
| :---: | :---: | :---: |
| ![直接超分人物](assets/direct-face.png) | ![默认精修人物](assets/new-face.png) | ![调光精修人物](assets/reference-face.png) |
| ![直接超分建筑](assets/direct-town.png) | ![默认精修建筑](assets/new-town.png) | ![调光精修建筑](assets/reference-town.png) |

<br/>

| 你想做什么 | 左上角 `#1` 开关 | 说明 |
| :--- | :---: | :--- |
| ⚡ 极速抽构图 | **全关** | 8 步预览，不写文件 |
| 🎯 最快出 4K、严守初稿五官 | **`5`** | 直接 `3×` 超分保存 |
| **⭐ 更细的远景与线条（默认）** | **`3 + 5`** | `2×` 重绘精修 + `3×` 保存 |
| 💡 改光源 / 补微纹理 | **`2` 或 `4`** | 分别在 `#49` / `#51` 填附加词或挂 LoRA |

<details>
<summary>🗺️ 查看工作流全景图</summary>

<br/>

![工作流全景布局](assets/workflow-overview.png)

</details>

<br/>

<a id="install"></a>

## ⚙️ 安装与上手

**1. 装 3 个节点包并重启**：[rgthree-comfy](https://github.com/rgthree/rgthree-comfy) · [Krea2_ComfyUI_Advanced](https://github.com/EricRollei/Krea2_ComfyUI_Advanced)（去网格）· [ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use)（清显存）

**2. 放 5 个基础模型（相对 `ComfyUI/`）**：

| 文件 | 目录 | 发布页 |
| :--- | :--- | :--- |
| `krea2_turbo_nvfp4.safetensors` | `models/diffusion_models/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) |
| `qwen_image_vae.safetensors` | `models/vae/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| `4x-AnimeSharp.pth` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/AnimeSharp/tree/main) |
| `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/2x-AnimeSharpV4/tree/main) |

**3. 跑起来**：下载 [`07-Krea2-4K.json`](07-Krea2-4K.json) 拖入 ComfyUI → 开关全关抽草稿 → 满意后点 **Use Last Queued Seed** 锁种 → 开 `3 + 5` 导出 `krea2_4k_final*.png`（复现上图直接把 `#8` 设为 `5282026`）。

<br/>

<sub>详细参数见 <a href="工作流说明.md">工作流说明</a> · 显存实测见 <a href="BENCHMARK.md">实测数据</a> · 59 款可选风格见 <a href="lora搭配手册.md">LoRA 搭配手册</a> · 仓库不分发模型权重。</sub>

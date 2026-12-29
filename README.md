# Krea 2 · 同一画风 4K 多阶段超分精修工作台

一套用于 ComfyUI 的 Krea 2 文生图工作流。先看构图，再按需调整光影、放大画面和精修纹理。默认从 **1280 × 720** 起步，输出 **3840 × 2160**。

**三个 LoRA 加载器均为空。** 安装下方列出的模型和节点后即可用底模出图。[LoRA 搭配手册](lora搭配手册.md)整理了 59 款可选 LoRA，附模型链接和参考图。

[空白版工作流 JSON](07-Krea2-4K.json) · [工作流说明](工作流说明.md) · [LoRA 搭配手册](lora搭配手册.md)

## 第一次使用

1. 准备支持 Krea 2 的 [ComfyUI](https://github.com/Comfy-Org/ComfyUI)，安装下方三个自定义节点包，按表格放好五个模型文件，然后重启 ComfyUI。
2. 打开上方 JSON 文件，点击 GitHub 的 **Download raw file**，将下载的 JSON 拖入 ComfyUI 画布。
3. 在左侧修改提示词。首次运行可保留三个空槽和默认开关，先看底模效果。
4. 运行后，在 ComfyUI 输出目录中查找文件名以 `krea2_4k_final` 开头的 PNG。

## 自定义节点

| 节点包 | 在工作流中的用途 |
| --- | --- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | 分组开关、统一种子、LoRA 加载器和分支切换 |
| [Krea2_ComfyUI_Advanced](https://github.com/EricRollei/Krea2_ComfyUI_Advanced) | 使用 EricKrea2DeGrid 减少网格纹理 |
| [ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) | 使用 easy cleanGpuUsed 清理显存 |

## 基础模型与放大模型

以下目录相对于 ComfyUI 安装目录。仓库只提供工作流和文档，模型文件请从各发布页获取。

| 文件 | 放置目录（相对 ComfyUI） | 发布页 |
|---|---|---|
| `krea2_turbo_nvfp4.safetensors` | `models/diffusion_models/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) |
| `qwen_image_vae.safetensors` | `models/vae/` | [Comfy-Org](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| `4x-AnimeSharp.pth` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/AnimeSharp/tree/main) |
| `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors` | `models/upscale_models/` | [Kim2091](https://huggingface.co/Kim2091/2x-AnimeSharpV4/tree/main) |

## 选择处理路线

| 目标 | 闸口 2 · 光影 | 闸口 3 · 放大 | 闸口 4 · 纹理 | 保存尺寸 |
| --- | --- | --- | --- | --- |
| 先看构图 | 关 | 关 | 关 | 1920 × 1080 |
| 保留初始光影，输出 4K | 关 | 开 | 关 | 3840 × 2160 |
| 默认路线 | 开 | 开 | 关 | 3840 × 2160 |
| 增加纹理精修 | 开 | 开 | 开 | 3840 × 2160 |

表中尺寸按默认画布和末端放大设置计算。闸口 5 仍会执行放大和保存。详见[各阶段的参数和调节方法](工作流说明.md)。

模型和参考图的使用条件以各自发布页为准。

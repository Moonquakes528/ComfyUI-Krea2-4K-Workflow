<div align="center">

<br/>

# 🎨 Krea 2 · 同一画风 4K 多阶段超分精修工作台

<br/>

用 **ComfyUI + Krea 2 Turbo** 先在小尺寸快速选构图，再按需调光、修整轮廓与补充纹理。<br/>
初始画幅可自由自定义，工作流按倍率逐级放大并输出高清成图。

<br/>

![ComfyUI](https://img.shields.io/badge/ComfyUI-Krea%202%20Turbo-2563eb?style=flat-square)
&nbsp;
![Upscale](https://img.shields.io/badge/Upscale-3x%20Pipeline-16a34a?style=flat-square)
&nbsp;
![VRAM](https://img.shields.io/badge/VRAM-8GB%20Friendly-0ea5e9?style=flat-square)
&nbsp;
![LoRA](https://img.shields.io/badge/Optional%20LoRAs-59%20Curated-8b5cf6?style=flat-square)

<br/>

**[📥 空白版工作流 JSON](07-Krea2-4K.json)**　·　**[📖 工作流说明](工作流说明.md)**　·　**[🎨 LoRA 搭配手册](lora搭配手册.md)**

<br/>

</div>

> [!TIP]
> **第一次使用无需下载任何 LoRA。**
>
> 三个加载器均已留空，装好下方 **3 个自定义节点包** 与 **5 个基础模型** 即可直接跑底模出图。需要换画风、调光影或补细节时，再按 [LoRA 搭配手册](lora搭配手册.md) 挑选。

<br/>

---

<br/>

## 🗺️ 工作流全景

上排从左到右是 **总控台 → 初稿 → 终版成图**，下排是三个可选精修闸口。**操作从左上角开始，成品在右上角直接看。**

<br/>

[![空白版工作流全景。上排为总控台、闸口 1 和 5，下排为闸口 2、3 和 4。](assets/workflow-overview.png)](assets/workflow-overview.png)

<p align="center"><em>点击全景图可放大查看 · 更多局部图见 <a href="工作流说明.md#controls">工作流说明</a></em></p>

<br/>

- **处理顺序**：`1 选构图` → `2 调光` → `3 放大并修结构` → `4 补纹理` → `5 超分保存`。

- **独立开关**：左上角总开关控制 `2 / 3 / 4`。关闭任意一项时，下一阶段自动接收前面最近一次有效结果。

- **折叠与路由**：底模、分块 VAE 与部分路由节点默认折叠（双击即可展开）；移动布局时，请保持上下排夹道中的 `Any Switch` 位于分组框外。

<br/>

---

<br/>

## ⚙️ 环境与模型准备

<br/>

### 1. 💻 按显存选择起步设置

| 显存档位 | 推荐起步设置 |
| :--- | :--- |
| **8 GB 显存** | 工作流按低显存场景设计。先用默认 **NVFP4** 底模、批量 `1`，关闭闸口 `2 / 3 / 4` 试跑；正常保存后再打开 `3` 测试完整 `3×` 精修路线。 |
| **12 GB+ 显存** | 可继续用 NVFP4；如需对比 FP8 精度，可另下 `krea2_turbo_fp8_scaled.safetensors`，双击展开底模节点 `#2` 切换。两者任选其一即可。 |

<br/>

<details>
<summary>🔧 显存不足时，ComfyUI 启动参数怎么选？（点击展开）</summary>

<br/>

先定位报错节点，确认批量为 `1` 并适当缩小初始画幅；仍不足时再逐项试用：

| 可选参数 | 作用与取舍 |
| :--- | :--- |
| `--lowvram` | 未启用动态显存管理时，可让文本编码器在 CPU 上运行；启用动态显存管理时可能不生效 |
| `--reserve-vram 2.5` | 为系统和其他程序预留 2.5 GB 显存，ComfyUI 可用显存会相应减少，按需微调 |
| `--cache-none` | 减少节点缓存占用；但再次运行时需重跑上游节点，反复调光/精修可能更慢 |

更多说明见 [ComfyUI 启动参数文档](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/cli_args.py)。

</details>

<br/>

### 2. 🧩 安装 3 个自定义节点包

请先确保 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 已支持 Krea 2，安装以下 3 个节点包并重启：

| 节点包 | 用途 |
| :--- | :--- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | 闸口总开关、全局统一种子、Power Lora Loader、Any Switch 分支路由 |
| [Krea2_ComfyUI_Advanced](https://github.com/EricRollei/Krea2_ComfyUI_Advanced) | 使用 `EricKrea2DeGrid` 在放大前抑制 2px 网格伪影 |
| [ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) | 使用 `easy cleanGpuUsed` 在末端超分前后释放显存 |

<br/>

### 3. 📦 准备 5 个基础模型

前三个为底模、文本编码器与 VAE，后两个为二次元专用放大模型（路径相对于 `ComfyUI/` 根目录；仓库不分发模型权重）：

| 模型文件 | 放置目录 | 官方发布页 |
| :--- | :--- | :--- |
| `krea2_turbo_nvfp4.safetensors` | `models/diffusion_models/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) |
| `qwen_image_vae.safetensors` | `models/vae/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| `4x-AnimeSharp.pth` | `models/upscale_models/` | [Kim2091 / AnimeSharp](https://huggingface.co/Kim2091/AnimeSharp/tree/main) |
| `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors` | `models/upscale_models/` | [Kim2091 / 2x-AnimeSharpV4](https://huggingface.co/Kim2091/2x-AnimeSharpV4/tree/main) |

<br/>

---

<br/>

## 🚀 简要使用说明

<br/>

### 🪜 四步上手

1. **导入工作流**：打开 [07-Krea2-4K.json](07-Krea2-4K.json) 点击 **Download raw file**，将 JSON 拖入 ComfyUI（按 `.` 键居中全屏）。

2. **先选构图**：左上角先关掉 `2 / 3 / 4`，输入提示词点运行，看 **「检查窗 1」**（`CFG 1.0`，负向条件已置零）。

3. **固定种子，按需增强**：构图满意后点 **「全局统一 Seed」** 中的回收按钮固定数值，再按下方路线表勾选开关并重新运行。

4. **查看并保存**：右上角 **「检查窗 5」** 预览终图，闸口 5 会自动保存 PNG（输出目录搜索 `krea2_4k_final`）。

<br/>

### 🧭 常用路线与输出倍率

设总控台 `#9` 的自定义初始画幅为 **`W × H`**，各路线输出倍率如下：

| 路线 | 闸口 2 · 光影 | 闸口 3 · 结构 | 闸口 4 · 纹理 | 输出尺寸 |
| :--- | :---: | :---: | :---: | :---: |
| ⚡ 试构图和提示词 | 关 | 关 | 关 | `1.5W × 1.5H` |
| 💡 只看光影前后对照 | 开 | 关 | 关 | `1.5W × 1.5H` |
| 🎯 保留初稿光线，直接精修放大 | 关 | 开 | 关 | `3W × 3H` |
| **⭐ 默认路线（调光 + 精修放大）** | **开** | **开** | **关** | **`3W × 3H`** |
| ✨ 额外补充微纹理 | 按需 | 开 | 开 | `3W × 3H` |

<br/>

> [!NOTE]
> **为什么关闭 `2 / 3 / 4` 仍会放大 `1.5×`？**  
> 闸口 5 始终会对最后一张有效图做 `2 × 0.75 = 1.5×` 末端超分并保存。

<br/>

- **💡 闸口 2（光影）**：`12 步 / 降噪 0.28`，适合调色温与明暗；原图光线合适时可直接关闭。

- **🔍 闸口 3（结构）**：`4 × 0.50 = 2.0×` 放大后 `14 步 / 降噪 0.24` 重绘，开启完整 `3×` 路线时启用。

- **✨ 闸口 4（纹理）**：`14 步 / 降噪 0.20`，仅在需要加强发丝、织物或纹样时开启；水彩与平涂建议跳过。

<br/>

### 📐 自定义画幅或跳过结构精修

初始画幅可在 `#9` 任意设置（建议宽高为 64 的倍数），完整路线输出 **`3W × 3H`**，也可按需修改 `#25` / `#46` 的缩放系数。

如果想跳过闸口 3、直接把初稿纯放大 **`3×`**（不跑扩散重绘）：关闭 `2 / 3 / 4`，把右上角 `#44` 换成 `4x-AnimeSharp.pth`，保留 `#46` 的 `0.75` 缩放即可。

<br/>

> [!WARNING]
> **重新开启闸口 3 前，务必把 `#44` 切回 2 倍模型 `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors`**，否则总倍率会变成 `6×`（`6W × 6H`），极易导致显存溢出。

<br/>

---

<br/>

## ⚠️ 避坑提示

- **重绘幅度与步数分开调**：本工作流使用标准 `KSampler`（`14 步 / 降噪 0.24` 仍执行 14 步采样，详见 [ComfyUI 采样器实现](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/samplers.py)）。担心人物变脸时，先固定种子并小幅降低 `denoise`，保留步数。

- **LoRA 槽留空时，开启的闸口仍会重采样**：要彻底跳过调光或微纹理，请直接关闭对应闸口。添加 LoRA 请将文件放入 `ComfyUI/models/loras/`，按 `R` 刷新列表，在对应槽位点 `Add Lora` 按本机文件名选用。

- **重新导入新版 JSON 时留意旧标签**：先另存自己调好的工作流，点 **`×`** 关闭旧标签后再拖入新 JSON。

<br/>

---

<br/>

## 📚 延伸阅读

- 📖 [**工作流说明（工作流说明.md）**](工作流说明.md)：[总控台与五闸口图解](工作流说明.md#gates) · [参数与 LoRA 分工](工作流说明.md#parameters) · [画幅换算公式](工作流说明.md#sizes) · [常见问题排查](工作流说明.md#help)

- 🎨 [**LoRA 搭配手册（lora搭配手册.md）**](lora搭配手册.md)：59 款可选 LoRA 的权重参考、触发词、模型主页与参考图

<br/>

<sub>*声明：模型、LoRA 及参考图的使用许可与版权条件均以各自发布页为准。*</sub>

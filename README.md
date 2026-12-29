<div align="center">

# 🎨 Krea 2 · 同一画风 4K 多阶段超分精修工作台

用 **ComfyUI + Krea 2 Turbo** 先在 `1280 × 720` 快速选构图，再按需调光、修整轮廓与补充纹理。<br/>
默认在 `2560 × 1440` 完成扩散精修，最后经二次元超分模型无损输出 **`3840 × 2160` 真 4K**。

![ComfyUI](https://img.shields.io/badge/ComfyUI-Krea%202%20Turbo-2563eb?style=flat-square)
![Output](https://img.shields.io/badge/Output-3840%C3%972160%204K-16a34a?style=flat-square)
![VRAM](https://img.shields.io/badge/VRAM-8GB%20Friendly-0ea5e9?style=flat-square)
![LoRA](https://img.shields.io/badge/Optional%20LoRAs-59%20Curated-8b5cf6?style=flat-square)

**[📥 空白版工作流 JSON](07-Krea2-4K.json)**　·　**[📖 新手指南](工作流说明.md)**　·　**[🎨 LoRA 搭配手册](lora搭配手册.md)**

</div>

> [!TIP]
> **第一次使用无需下载任何 LoRA。** 三个加载器均已留空，装好下方 **3 个自定义节点包** 与 **5 个基础模型** 即可直接跑通底模出图。想换画风、调光影或补细节时，再从 [LoRA 搭配手册](lora搭配手册.md) 挑选。

---

## 🗺️ 工作流全景

上排从左到右是 **总控台 → 初稿 → 终版成图**，下排是三个可选精修闸口。**操作从左上角开始，成品在右上角直接看。**

[![空白版工作流全景。上排为总控台、闸口 1 和 5，下排为闸口 2、3 和 4。](assets/workflow-overview.png)](assets/workflow-overview.png)

<p align="center"><em>点击全景图可放大查看 · 新手指南内含<a href="工作流说明.md#controls">总控台与五个闸口的逐块高清图解</a></em></p>

- **处理顺序**：`1 选构图` → `2 调光` → `3 放大并修结构` → `4 补纹理` → `5 超分保存`。
- **独立开关**：左上角总开关控制 `2 / 3 / 4`。关闭任意一项时，下一阶段自动接收前面最近一次有效结果。
- **折叠与路由**：底模、分块 VAE 与部分路由节点默认折叠（双击即可展开）；移动节点时请保持上下排夹道中的 `Any Switch` 位于分组框外，避免被总开关一并静音。

---

## ⚙️ 环境与模型准备

### 1. 💻 按显存选择起步设置

| 显存档位 | 推荐起步设置 |
| :--- | :--- |
| **8 GB 显存** | 工作流按低显存场景设计。建议先用默认 **NVFP4** 底模、批量设为 `1`，关闭闸口 `2 / 3 / 4` 试跑；正常保存后再单独打开 `3` 测试 2K 精修与 4K 输出。 |
| **显存较充足（12 GB+）** | 可继续用 NVFP4；如需对比 FP8 精度，可另下 `krea2_turbo_fp8_scaled.safetensors`，双击展开总控台底模节点 `#2` 切换。两者任选其一即可。 |

<details>
<summary>🔧 显存不足时，ComfyUI 启动参数怎么选？（点击展开）</summary>

<br/>

先定位报错节点，确认批量为 `1`，尝试将初始画布降到 `1024 × 576`；仍不足时再逐项试用：

| 可选参数 | 作用与取舍 |
| :--- | :--- |
| `--lowvram` | 未启用动态显存管理时，可让文本编码器在 CPU 上运行；启用动态显存管理时可能不生效 |
| `--reserve-vram 2.5` | 为系统和其他程序预留 2.5 GB 显存，ComfyUI 可用显存会相应减少，按需微调 |
| `--cache-none` | 减少节点缓存占用；但再次运行时需重跑上游节点，反复调光/精修可能更慢 |

实际显存占用与速度受硬件、模型版本、画幅和运行环境影响，详见 [ComfyUI 启动参数文档](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/cli_args.py)。

</details>

### 2. 🧩 安装 3 个自定义节点包

请先确保 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 已支持 Krea 2，通过节点管理器搜索或按仓库说明安装以下 3 个节点包并重启：

| 节点包 | 用途 |
| :--- | :--- |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | 闸口总开关、全局统一种子、Power Lora Loader、Any Switch 分支路由 |
| [Krea2_ComfyUI_Advanced](https://github.com/EricRollei/Krea2_ComfyUI_Advanced) | 使用 `EricKrea2DeGrid` 在放大前抑制 2px 网格伪影 |
| [ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) | 使用 `easy cleanGpuUsed` 在末端超分前后释放显存 |

### 3. 📦 准备 5 个基础模型

前三个为底模、文本编码器与 VAE，后两个为二次元专用放大模型（路径相对于 `ComfyUI/` 根目录；仓库不分发模型权重）：

| 模型文件 | 放置目录 | 官方发布页 |
| :--- | :--- | :--- |
| `krea2_turbo_nvfp4.safetensors` | `models/diffusion_models/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/diffusion_models) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) |
| `qwen_image_vae.safetensors` | `models/vae/` | [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) |
| `4x-AnimeSharp.pth` | `models/upscale_models/` | [Kim2091 / AnimeSharp](https://huggingface.co/Kim2091/AnimeSharp/tree/main) |
| `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors` | `models/upscale_models/` | [Kim2091 / 2x-AnimeSharpV4](https://huggingface.co/Kim2091/2x-AnimeSharpV4/tree/main) |

---

## 🚀 简要使用说明

### 🪜 四步上手

1. **导入工作流**：打开 [07-Krea2-4K.json](07-Krea2-4K.json) 点击 **Download raw file**，将 JSON 拖入 ComfyUI（按 `.` 键居中全屏）。
2. **先选构图**：左上角先关掉 `2 / 3 / 4`，保留示例提示词或写入自己的场景，点运行看 **「检查窗 1」**（`CFG 1.0`，负向条件已置零）。
3. **固定种子，按需增强**：构图满意后点击 **「全局统一 Seed」** 中的回收按钮（确认数值从 `-1` 变为具体数字），再按下方路线表勾选开关并重新运行。
4. **查看并保存**：右上角 **「检查窗 5」** 预览终图，闸口 5 会自动保存 PNG（在输出目录搜索 `krea2_4k_final`）。

### 🧭 常用路线与输出尺寸

基于默认画布 `1280 × 720` 与末端 `2 倍放大 × 0.75 缩放`：

| 路线 | 闸口 2 · 光影 | 闸口 3 · 结构 | 闸口 4 · 纹理 | 保存尺寸 |
| :--- | :---: | :---: | :---: | :---: |
| ⚡ 试构图和提示词 | 关 | 关 | 关 | `1920 × 1080` |
| 💡 只看光影前后对照 | 开 | 关 | 关 | `1920 × 1080` |
| 🎯 保留初稿光线，直接出 4K | 关 | 开 | 关 | `3840 × 2160` |
| **⭐ 默认路线（调光后出 4K）** | **开** | **开** | **关** | **`3840 × 2160`** |
| ✨ 额外补充微纹理 | 按需 | 开 | 开 | `3840 × 2160` |

> [!NOTE]
> **为什么关闭 `2 / 3 / 4` 仍会保存 `1920 × 1080`？**  
> 闸口 1 的初稿为 `1280 × 720`，闸口 5 始终会对最后一张有效图做 `2 × 0.75 = 1.5 倍` 末端放大并保存。

- **💡 闸口 2（光影）**：`12 步 / 降噪 0.28`，适合调色温与明暗；原图光线合适时可直接关闭。
- **🔍 闸口 3（结构）**：`4 倍放大 → 0.50 缩放`（`2560 × 1440`），`14 步 / 降噪 0.24`，默认 4K 路线必须开启。
- **✨ 闸口 4（纹理）**：`14 步 / 降噪 0.20`，仅在需要加强发丝、织物或纹样时开启；水彩与平涂建议跳过。

### 📐 换画幅或跳过结构精修

默认路线将初始宽高各放大 **3 倍**：
- 竖屏立绘：`896 × 1152` → **`2688 × 3456`**
- 竖版 4K：`720 × 1280` → **`2160 × 3840`**
- 1:1 方图：`1024 × 1024` → **`3072 × 3072`**

如果想跳过闸口 3、直接把 `1280 × 720` 初稿纯放大到 4K：关闭 `2 / 3 / 4`，把右上角 `#44` 换成 `4x-AnimeSharp.pth`，保留 `#46` 的 `0.75` 缩放。

> [!WARNING]
> **重新开启闸口 3 前，务必把 `#44` 切回 2 倍模型 `2x-AnimeSharpV4_Fast_RCAN_PU.safetensors`**，否则 2K 图再过 4 倍放大可能拉出 8K 中间图导致显存溢出。

---

## ⚠️ 避坑提示

- **重绘幅度与步数分开调**：本工作流使用标准 `KSampler`（`14 步 / 降噪 0.24` 仍执行 14 步采样，详见 [ComfyUI 采样器实现](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/samplers.py)）。担心人物变脸时，先固定种子并小幅降低 `denoise`，保留步数。
- **LoRA 槽留空时，开启的闸口仍会重采样**：要彻底跳过调光或微纹理，请直接关闭对应闸口。添加 LoRA 请将文件放入 `ComfyUI/models/loras/`，按 `R` 刷新列表，在对应槽位点 `Add Lora` 按本机文件名选用。
- **重新导入新版 JSON 时留意旧标签**：先另存自己调好的工作流，点 **`×`** 关闭旧标签后再拖入新 JSON。

---

## 📚 延伸阅读

- 📖 [**新手指南（工作流说明.md）**](工作流说明.md)：[逐个闸口的局部图解](工作流说明.md#gates) · [控制变量调参法](工作流说明.md#parameters) · [三套完整 LoRA 搭配实例](工作流说明.md#lora) · [常见问题排查](工作流说明.md#help)
- 🎨 [**LoRA 搭配手册（lora搭配手册.md）**](lora搭配手册.md)：59 款可选 LoRA 的权重参考、触发词、模型主页与参考图

<sub>*声明：模型、LoRA 及参考图的使用许可与版权条件均以各自发布页为准。*</sub>

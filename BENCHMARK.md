# 海风经过车站 · A Breeze at the Station

[中文](README.md) · [English](README.en.md) · [JSON](07-Krea2-4K.json)

## 同种子对照 / Same-seed comparison

| 路线 / Route | 开关 / Enabled | 步数 / Steps | 输出 / Output | 秒 / Seconds | GPU 占用最高采样值 / MiB |
| --- | --- | ---: | --- | ---: | ---: |
| 草稿 / Draft | — | 8 | 1280 × 720 | 104.9 | 2012 |
| 直接超分 / Direct | 5 | 8 | 3840 × 2160 | 115.3 | 4572 |
| 原版 / Previous | 2 + 3 + 5 | 34 | 3840 × 2160 | 599.5 | 4572 |
| 新版 / New | 3 + 5 | 22 | 3840 × 2160 | 461.5 | 4570 |

原版与新版的初稿 RGB 像素逐一相同。新版默认跳过 12 步调光，保留 14 步结构精修。本次新版比原版少用 138.0 秒。直接超分路线用于判断额外重绘是否值得。四条路线各运行一次，耗时不代表其他显卡或画风。

The draft pixels matched across all four runs. The new default skips 12 lighting steps and keeps the 14-step refinement pass. It took 138.0 fewer seconds in this run. Each route ran once. Disk caching, model residency and background activity can affect the measurements.

## 复现 / Reproduce

1. 下载 [JSON](07-Krea2-4K.json)，将 `#8` 设为 `5282026`，保留 `#6` 的提示词。三个 LoRA 加载器留空。
2. 在 `#1` 仅开启表内编号，批量 1。新版的默认路线为 3 + 5。要比较旧版，请用[原版 JSON](https://github.com/Moonquakes528/ComfyUI-Krea2-4K-Workflow/blob/5ed062f0cf0483bc155cd3e284a63a01d27c2906/07-Krea2-4K.json)，填入相同的提示词和种子，并保留旧版默认开关。

Use seed `5282026`, batch size 1, the prompt below and no LoRAs. Enable only the groups in the table. For the previous default, use the [original JSON](https://github.com/Moonquakes528/ComfyUI-Krea2-4K-Workflow/blob/5ed062f0cf0483bc155cd3e284a63a01d27c2906/07-Krea2-4K.json) and replace its prompt and seed.

```text
Cinematic Japanese anime background art, wide landscape illustration. In the left foreground, a young adult woman in profile with windswept short dark hair, a jade hairpin, an ivory cable-knit sweater and a bright vermilion scarf leans on the wooden railing of a seaside train platform, gazing to the right. Below, terracotta rooftops tumble to a turquoise bay with tiny white sailboats, distant islands and towering sunlit summer clouds. Amber rim light, deep blue shadows, fine ink contours, luminous hand-painted gouache, atmospheric perspective, intricate coastal architecture, expressive painterly brushwork.
```

| 环境 / Environment | 配置 / Configuration |
| --- | --- |
| GPU | NVIDIA GeForce RTX 4060 Laptop GPU · 8 GB |
| 系统 / System | Debian · 16 GB RAM · NVMe |
| ComfyUI | 0.49.0 · frontend 1.62.3 · PyTorch 2.6.0+cu124 |
| 节点 / Nodes | rgthree-comfy 1.0.2612152349 · ComfyUI-Easy-Use f552f40 · Krea2_ComfyUI_Advanced 4f405d2 |
| 模型 / Models | Krea 2 Turbo NVFP4 · Qwen3-VL 4B FP8 · Qwen Image VAE · 4× AnimeSharp · 2× AnimeSharpV4 Fast RCAN PU |
| 采样 / Sampling | Euler · simple · CFG 1.0 · 1280 × 720 · seed 5282026 |
| VAE | 512 px tiles · 64 px overlap |

## 测量方法 / Method

- 按新版、原版、直接超分、草稿顺序，在同一临时实例串行运行。计时取 ComfyUI 的执行开始至成功结束，包含推理和输出，不含排队及服务启动。显存用 `nvidia-smi` 每 0.5 秒采样整卡，含桌面和其他进程，可能漏掉瞬时峰值。
- The runs shared a temporary server in the order new, previous, direct, draft. Times span ComfyUI execution start to success, including output. GPU figures are the highest whole-device readings sampled every 0.5 seconds, including other processes. Short spikes can be missed.
- 启动参数 / Launch flags — `--lowvram --reserve-vram 6.1 --disable-pinned-memory --cache-none`. Linux cgroup MemoryHigh 4340 MiB, MemoryMax 4900 MiB. `MALLOC_ARENA_MAX=2`, `MALLOC_TRIM_THRESHOLD_=131072`. Only the three required node packs were enabled.
- 这是本机为限制内存压力使用的保守设置。预留 6.1 GB 会减少可用显存并增加卸载开销，不建议直接照搬。此前原版在日常配置下运行时系统内存耗尽，另一次 `--novram` 试跑遇到超分模型与图像设备不一致。两次失败均未计入表格。
- The test profile favors memory limits over speed. Reserving 6.1 GB leaves less VRAM for inference and can slow offloading. Two preliminary attempts are excluded. One ran out of system RAM under the everyday configuration. The other hit a device mismatch during upscaling with `--novram`.
- 局部图按左上角起点直接裁切，无二次锐化。Crop coordinates in pixels, measured from the top left, are (1320, 423) and (2325, 1215). Both crops are 510 × 510.
- 初稿 / Draft RGB SHA-256 · `31b23e9868d97a83acf10280a264bf6d06726041f09acf93f121e27367f465d9`

## 分支验证 / Routing checks

在 ComfyUI 前端切换 2、3、4、5 的全部 16 种组合，检查导出的采样器、保存节点和自动路由。上表四条路线实际出图。另做一次 512 × 288 小图测试，打开 2 和 4，分别使用 `golden-backlit-haze-comfy`（0.35）和 `Detailer-KREA2`（0.25），各采样阶段 2 步，成功生成光影与纹理对比图。这次只验证分支执行，不评价 LoRA 画质。

All 16 switch combinations were checked in the ComfyUI frontend. The table covers the four rendered routes. A separate 512 × 288 smoke test ran groups 2 and 4 with independent prompts and LoRAs, two steps per sampler. Both comparison previews were produced. This small test is excluded from the performance results.

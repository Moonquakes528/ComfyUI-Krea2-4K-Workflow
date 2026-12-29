# 🎨 LoRA 搭配手册 · Krea 2

**[🏠 返回首页](README.md)** · **[📥 工作流 JSON](07-Krea2-4K.json)** · **[📖 新手指南](工作流说明.md)**

下表整理了 **59 款可选 LoRA**，按功能分为主画风、光影与细节三类，并附上原发布页链接与参考图。

## 在工作流中使用

| 类型 | 加载位置 | 触发词位置 |
| --- | --- | --- |
| 主画风 | `#5` | `#6` 基础提示词 |
| 光影 | `#14`，打开 2 | `#49` 的 `string_b` |
| 纹理 | `#32`，打开 4 | `#51` 的 `string_b` |

先固定种子，再逐项试用。光影和纹理追加词只传入对应阶段。示例图使用底模，复现时请保持三处 LoRA 为空。

表内区间供选择起始权重。两款 LoRA 的小图运行记录见[分支验证](BENCHMARK.md)，其余条目未逐项验证。参考图链接指向外部发布页，不能据此推断当前工作流的输出。未列触发词时请核对对应版本的原始说明。每款模型的使用和分发条件以发布者为准。

> **快速跳转**：[🖌️ 1. 主画风](#1-主画风) · [💡 2. 光影](#2-光影) · [✨ 3. 细节](#3-细节) · [🧩 4. 可用搭配](#4-可用搭配)

---

<a id="1-主画风"></a>

## 🖌️ 1. 主画风

### 🌟 审美打底（百搭，可单用或垫在画师风下面）

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `KREA_MIDJ_1.safetensors`<br>[Civitai](https://civitai.com/models/2751419?modelVersionId=3095398) | `0.30–0.55` | 未列 | **Midjourney 综合审美**<br>偏电影感构图，用环境光突出布料、金属等材质，适合人像与奇幻场景。 | [参考图](https://civitai.com/images/135645484) |
| `Midjourney_Niji_KREA2_v1.safetensors`<br>[Civitai](https://civitai.com/models/2818006?modelVersionId=3178525) | `0.40–0.65` | `mniji style` | **Midjourney Niji 动漫风**<br>日系动漫五官、清晰轮廓与戏剧性光影，适合动态人物和动画海报。 | [参考图](https://civitai.com/images/138181155) |
| `NIJISIS_krea2_V_2.safetensors`<br>[Civitai](https://civitai.com/models/2863875?modelVersionId=3375347) | `0.35–0.55` | `NijiSIS` | **NIJISIS · Niji 动漫风**<br>清透上色，明暗色块分明，冷暖对比突出人物表情和发饰。 | [参考图](https://civitai.com/images/144398893) |
| `krea2-masterpieces-v51.safetensors`<br>[Civitai](https://civitai.com/models/929497?modelVersionId=3077110) | `0.30–0.50` | `masterpiece, very aesthetic` | **Masterpiece 综合审美**<br>影响构图、配色和细节分布，适合尝试更完整的插画构图。 | [参考图](https://civitai.com/images/135097140) |

### 🌸 日系精致画师风

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `Krea2Rella_c1-st8000.safetensors`<br>[Civitai](https://civitai.com/models/2752705?modelVersionId=3096998) | `0.45–0.65` | 未列 | **Rella 风**<br>清冷配色、几何光影与大面积留白，适合有秩序感的角色海报。 | [参考图](https://civitai.com/images/135690341) |
| `ATDAN_c1-st6000.safetensors`<br>[Civitai](https://civitai.com/models/2926118?modelVersionId=3311130) | `0.50–0.70` | 无需 | **ATDAN 风**<br>柔亮透光，发丝、皮肤和轻薄衣料的高光细腻，画面轻盈。 | [参考图](https://civitai.com/images/142294012) |
| `hiten1_c1-st6000.safetensors`<br>[Civitai](https://civitai.com/models/2928515?modelVersionId=3314160) | `0.50–0.70` | `Hiten anime style` | **Hiten 风**<br>暖色柔光、细腻发丝与自然环境光，适合日常、街景和祭典人物。 | [参考图](https://civitai.com/images/142380580) |
| `Krea2anmiStyle_c1-st8000.safetensors`<br>[Civitai](https://civitai.com/models/2783605?modelVersionId=3135342) | `0.50–0.70` | 未列 | **Anmi 风**<br>明快清透的浅色搭配，线条纤细，人物表情灵动，服饰装饰精巧。 | [参考图](https://civitai.com/images/136891773) |
| `kazutake-hazano_k2_v1.safetensors`<br>[Civitai](https://civitai.com/models/2210902?modelVersionId=3145974) | `0.45–0.65` | `4x0style` | **Kazutake Hazano 风**<br>日系细线稿，浅色平涂配柔和阴影，适合清新的日常角色插画。 | [参考图](https://civitai.com/images/137223072) |
| `z3zz4-k2-6_c1-st6000.safetensors`<br>[ModelScope](https://www.modelscope.cn/models/storyaura/z3zz4-k2-6/files) | `0.35–0.55` | 未列 | **Z3ZZ4 日系插画**<br>细线勾勒发丝与衣褶，阴影成块，色彩偏沉静，适合人物与室内场景。 | — |
| `V1.safetensors`<br>[Civitai](https://civitai.com/models/2871557?modelVersionId=3244454) | `0.40–0.60` | `nk7style.` | **半写实 Niji 风**<br>保留动漫五官比例，用渐变明暗塑造鼻梁、脸颊与发丝，人物更立体。 发布页名称为 Semi-realistic Niji style。 | [参考图](https://civitai.com/images/140153865) |

### ⚔️ 冷冽厚涂 / 大片张力 / 先锋艺术

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `Guweiz_Krea2_c1-st5000.safetensors`<br>[Civitai](https://civitai.com/models/2767243?modelVersionId=3138448) | `0.50–0.75` | `guw31z` | **Guweiz 暗调厚涂**<br>大面积深色背景配局部冷暖光，突出人物轮廓，适合都市夜景和奇幻叙事。 | [参考图](https://civitai.com/images/136970163) |
| `liduke_c1-st4000.safetensors`<br>[Civitai](https://civitai.com/models/2771378?modelVersionId=3120274) | `0.50–0.70` | 未列 | **Liduke 角色设计风**<br>轮廓利落，服装剪裁、配饰与装备结构突出，适合时装和战术角色立绘。 | [参考图](https://civitai.com/images/136414837) |
| `wlop_c1-st4000.safetensors`<br>[Civitai](https://civitai.com/models/2637182?modelVersionId=3144730) | `0.45–0.70` | `w10p` | **WLOP 唯美厚涂**<br>松散笔触配局部锐利高光，擅长表现逆光下的铠甲、烟云与奇幻人物。 | [参考图](https://civitai.com/images/137185805) |
| `MTP_Style_000005000.safetensors`<br>[Civitai](https://civitai.com/models/2785232?modelVersionId=3138012) | `0.45–0.65` | `MTP_style` | **Midjourney 油画厚涂**<br>用成片短笔触表现光影与颜料堆叠感，适合厚重、有肌理的插画。 | [参考图](https://civitai.com/images/136957838) |
| `Krea_2_demizu_posuka_style_c1-st4000.safetensors`<br>[Civitai](https://civitai.com/models/2925812?modelVersionId=3310765) | `0.50–0.75` | 无需 | **出水ぽすか（Demizu Posuka）风**<br>夸张广角透视、密集手绘线稿，适合奇幻建筑、复杂室内和俯视大场景。 | [参考图](https://civitai.com/images/142284038) |
| `Mika_Pikazo_Krea2.safetensors`<br>[Civitai](https://civitai.com/models/1453194?modelVersionId=3327678) | `0.50–0.75` | 未列 | **Mika Pikazo 风**<br>高饱和撞色、几何图案与动感构图，适合潮流头像和视觉海报。 | [参考图](https://civitai.com/images/142820163) |
| `Moebius_Krea2_c1-st4000.safetensors`<br>[Civitai](https://civitai.com/models/2767243?modelVersionId=3114948) | `0.50–0.75` | `m03b1us` | **墨比斯（Moebius）风**<br>法漫清线、细密轮廓与淡彩平涂，适合科幻世界、奇异道具和街景。 | [参考图](https://civitai.com/images/136254997) |

### 🎞️ 水彩 / 复古动画 / 梦幻 / 半写实

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `AquarelleKrea2.safetensors`<br>[Civitai](https://civitai.com/models/2739147?modelVersionId=3119209) | `0.50–0.75` | `aquarelle` | **Aquarelle 复古动漫水彩**<br>钢笔墨线保留清晰轮廓，透明水彩在色块间晕开，适合复古漫画插画。 | [参考图](https://civitai.com/images/136383618) |
| `Krea2_WaterColor_Iwano_Esthetic_c1-st10000.safetensors`<br>[Civitai](https://civitai.com/models/2773625?modelVersionId=3123049) | `0.50–0.75` | 未列 | **Iwano 和纸水彩**<br>湿画法渗色、纸张纹理和自然留白，整体低对比，适合清雅绘本。 | [参考图](https://civitai.com/images/136507952) |
| `Ember_Cel_krea.safetensors`<br>[Civitai](https://civitai.com/models/2790733?modelVersionId=3144987) | `0.50–0.75` | `embercel` | **Ember Cel 赛璐璐动画**<br>偏欧美卡通，线条干净，用平涂色块和硬边阴影塑形，适合动画分镜。 | [参考图](https://civitai.com/images/137193357) |
| `retroanime.safetensors`<br>[Krea 官方](https://huggingface.co/krea/Krea-2-LoRA-retroanime) | `0.55–0.80` | `Purple retro anime style` | **Krea 官方复古动画**<br>怀旧紫调、手绘色块与分层剪影，带有上世纪八九十年代动画的气氛。 | [参考图](https://civitai.com/images/134684467) |
| `krea2_auroraNostalgia(极光旧梦)-AURORAL-1.3_r64.safetensors`<br>[Civitai](https://civitai.com/models/3001800?modelVersionId=3518667) | `0.45–0.65` | 无需 | **极光旧梦 1.3**<br>复古柔光、发丝逆光和朦胧光晕。相较 1.1，作者着重调整服饰细节与面部明暗过渡。 示例未注明是否采用 r64。 | [参考图](https://civitai.com/images/152297155) |
| `krea2_auroraNostalgia(极光旧梦)-AURORAL-1.1.safetensors`<br>[Civitai](https://civitai.com/models/3001800?modelVersionId=3428650) | `0.45–0.65` | 无需 | **极光旧梦 1.1**<br>复古暖色、柔和光斑与有层次的环境光，适合怀旧室内和日常人物插画。 | [参考图](https://civitai.com/images/146776202) |
| `Japanese-semi-realistic-anime-Krea2-v1.safetensors`<br>[Civitai](https://civitai.com/models/2965293?modelVersionId=3359804) | `0.45–0.65` | `Japanese semi-realistic anime` | **日系半写实 / 2.5D**<br>加强面部体积、发丝光泽与缎面衣料质感，介于动漫插画和写实人像之间。 | [参考图](https://civitai.com/images/143873457) |
| `krea2Darkrealism_v1_fp16_r32.safetensors`<br>[工作流发布包](https://github.com/kailongshu/comfyui-krea2-workflow-05/releases/tag/v1.0) | `0.45–0.65` | 未列 | **Darkrealism 暗调写实**<br>偏摄影质感，强调深色衣物、环境阴影与侧光反差。本机试用时部分权重未加载。 | — |

---

<a id="2-光影"></a>

## 💡 2. 光影

### 💎 MJ 专属光影

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `MidJourney chiaroscuro.safetensors`<br>[Civitai](https://civitai.com/models/2764520?modelVersionId=3111501) | `0.25–0.45` | 无需 | **MJ 明暗对照法**<br>集中主光照亮脸部或主体，大面积暗部形成强烈反差，适合戏剧性肖像。 | [参考图](https://civitai.com/images/136136748) |
| `aumirageV2.safetensors`<br>[Civitai](https://civitai.com/models/2744307?modelVersionId=3148897) | `0.30–0.55` | `m1V8` | **Aurelia Mirage V2**<br>用反光表面、明暗层次和局部高光塑造电影感，适合奇幻肖像、时装和室内叙事。 | [参考图](https://civitai.com/images/137316120) |
| `opalDream.safetensors`<br>[Civitai](https://civitai.com/models/2744307?modelVersionId=3086671) | `0.30–0.55` | `m1V8` | **Opal Dream**<br>用柔和高光、景深和梦幻色调塑造氛围，适合人物与超现实场景。 触发词取自系列说明。 | [参考图](https://civitai.com/images/135387151) |
| `emerald.safetensors`<br>[Civitai](https://civitai.com/models/2744307?modelVersionId=3089657) | `0.30–0.55` | `m1V8` | **Emerald Reverie**<br>用柔和珠光和反射色丰富亮部，适合晶体、首饰和幻想题材。不会固定生成祖母绿配色。 | [参考图](https://civitai.com/images/135475853) |

### 🌤️ 自然光与双向控光

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `KGodRays.safetensors`<br>[Civitai](https://civitai.com/models/2809415?modelVersionId=3168099) | `0.25–0.50` | `KGodRays` | **God Rays 体积光**<br>让穿过高窗、云层或树冠的光束在空气中显形，适合有雾气和纵深的场景。 | [参考图](https://civitai.com/images/137872493) |
| `krea2_9d6_komorebeams_v01.safetensors`<br>[Civitai](https://civitai.com/models/2749124?modelVersionId=3092538) | `0.30–0.55` | `komorebeams` | **KomoreBeams 动漫光感**<br>带有 2.5D 动画上色和明亮轮廓光。想画树荫下的斑驳日光，建议另写树冠和叶隙光斑。 | [参考图](https://civitai.com/images/135554341) |
| `gobo_shadow_style.safetensors`<br>[Civitai](https://civitai.com/models/2821406?modelVersionId=3182629) | `0.30–0.55` | `gobo_shadow_style` | **Gobo 投影光**<br>模拟百叶窗、格栅、枝叶在脸部和墙面投下的有形阴影，适合强调光影图案。 | [参考图](https://civitai.com/images/138281008) |
| `WarmLightSlider-KREA2_v1.safetensors`<br>[Civitai](https://civitai.com/models/2764310?modelVersionId=3111233) | `-0.60～+0.80` | 未列 | **Warm Light 冷暖滑块**<br>正值偏暖金色日光，负值偏冷暗。示例为正向暖光，想控制色温时可从零开始调。 | [参考图](https://civitai.com/images/136127722) |

### 🌙 戏剧暗调与特色氛围光

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `Moodlit_-_Make_lighting_more_interesting_and_dramatic_epoch_20.safetensors`<br>[Civitai](https://civitai.com/models/2829780?modelVersionId=3193585) | `0.30–0.55` | `moodlit` | **Moodlit 戏剧打光**<br>让局部灯光和环境色落在人物身上，适合霓虹街角、昏暗室内和情绪人像。 词栏取自作者样图。 | [参考图](https://civitai.com/images/138691879) |
| `dramatic_dark_lighting_krea2.safetensors`<br>[Civitai](https://civitai.com/models/2477155?modelVersionId=3167935) | `0.30–0.55` | `A dimly lit scene featuring` | **Cinematic Dark Lighting**<br>降低大面积环境亮度，用局部灯光保留主体轮廓，适合暗调电影场景。将短语放在主语前。 | [参考图](https://civitai.com/images/137869108) |
| `Noctilume_Style.safetensors`<br>[同名模型，仅供参考](https://civitai.com/models/2853372?modelVersionId=3222445) | `0.30–0.55` | 待核实 | **Noctilume 夜色参考**<br>本地版本待确认，配图仅示意夜景中的局部光照。 | [氛围参考](https://civitai.com/images/139545240) |
| `light_c1-st7000.safetensors`<br>[Civitai](https://civitai.com/models/2908126?modelVersionId=3355484) | `0.25–0.45` | `baka` | **白艺术光影**<br>突出局部受光与明暗交界，适合树影、窗光和花叶间的斑驳光线。 作者部分样图叠用了其他 LoRA。 | [参考图](https://civitai.com/images/143722902) |
| `light_krea2_loraholic.safetensors`<br>[Civitai](https://civitai.com/models/2764018?modelVersionId=3110877) | `0.20–0.45` | 未列 | **Light Slider 暗部调节**<br>正向增强时压暗背景，保留主体受光区域，适合突出明暗层次。 | [参考图](https://civitai.com/images/136116994) |
| `Afterlight_v1.safetensors`<br>[Civitai](https://civitai.com/models/2776767?modelVersionId=3126819) | `0.20–0.40` | 未列 | **Afterlight 黄昏余晖**<br>增加低角度金色逆光、发丝轮廓光与柔雾，背景也可能出现散景。 | [参考图](https://civitai.com/images/136623130) |
| `luminous-anime-film-comfy.safetensors`<br>[Hugging Face](https://huggingface.co/ilkerzgi/krea-2-luminous-anime-film-lora) | `0.25–0.45` | `luminous anime film style` | **动画电影日光**<br>通透蓝天、明亮云层与带色阴影，适合晴日街景、海边和户外动画场景。 | [参考图](https://huggingface.co/ilkerzgi/krea-2-luminous-anime-film-lora/blob/main/images/ex_1.png) |
| `luminous-nocturnal-bloom-comfy.safetensors`<br>[Hugging Face](https://huggingface.co/ilkerzgi/krea-2-luminous-nocturnal-bloom-lora) | `0.25–0.45` | `luminous nocturnal bloom style` | **夜色微光**<br>深蓝夜色配柔和光晕与水面反光，适合月夜、雨巷和有绘画感的夜景。 | [参考图](https://huggingface.co/ilkerzgi/krea-2-luminous-nocturnal-bloom-lora/blob/main/images/ex_2.png) |
| `amber-dusk-anime-comfy.safetensors`<br>[Hugging Face](https://huggingface.co/ilkerzgi/krea-2-amber-dusk-anime-lora) | `0.30–0.55` | `amber dusk anime style` | **Amber Dusk 动画暮色**<br>用橘粉色晚霞、远处冷色暗部和前景剪影表现日落时分，适合海港、街道与山景。 | [参考图](https://huggingface.co/ilkerzgi/krea-2-amber-dusk-anime-lora/blob/main/images/ex_2.png) |
| `golden-backlit-haze-comfy.safetensors`<br>[Hugging Face](https://huggingface.co/ilkerzgi/krea-2-golden-backlit-haze-lora) | `0.25–0.50` | `golden backlit haze style` | **Golden Backlit Haze**<br>在逆光里加入金色薄雾与柔亮边缘，拉开前后景距离，适合日落街景和剪影。 | [参考图](https://huggingface.co/ilkerzgi/krea-2-golden-backlit-haze-lora/blob/main/images/ex_3.png) |
| `cobalt-nightglow-lantern-comfy.safetensors`<br>[Hugging Face](https://huggingface.co/ilkerzgi/krea-2-cobalt-nightglow-lantern-lora) | `0.30–0.55` | `cobalt nightglow lantern style` | **Cobalt Nightglow 蓝夜灯火**<br>深钴蓝夜色衬托橙黄灯笼，让光源在水面、地面和周围物体上留下暖色反光。 | [参考图](https://huggingface.co/ilkerzgi/krea-2-cobalt-nightglow-lantern-lora/blob/main/images/ex_3.png) |
| `Bioluminescent Glow .safetensors`<br>[Civitai](https://civitai.com/models/2840368?modelVersionId=3206186) | `0.30–0.55` | `bioglow` | **生物荧光**<br>在皮肤纹路、机械缝隙或植物脉络中加入自发光的线条，适合暗色科幻和奇幻题材。 | [参考图](https://civitai.com/images/139004148) |

---

<a id="3-细节"></a>

## ✨ 3. 细节

使用细节 LoRA 时，先启用闸口 4，再点击细节槽里的 `Add Lora` 选择本机文件。

| LoRA 文件名与链接 | 叠加参考权重 | 触发词 | 画风与效果 | 参考图 |
| :--- | :---: | :--- | :--- | :---: |
| `Detailer-KREA2.safetensors`<br>[Civitai](https://civitai.com/models/2729908?modelVersionId=3068874) | `-0.50～+0.70` | 未列 | **全局细节滑块**<br>正向加强衣纹、发丝和环境质感，反向可尝试简化细节。图中 6 是作者演示值。 | [参考图](https://civitai.com/images/134832051) |
| `Detail Enhancement & DoF Slider Krea2细节景深滑块.safetensors`<br>[Civitai](https://civitai.com/models/2780808?modelVersionId=3131832) | `0–0.70` | 未列 | **细节与景深滑块**<br>增强主体纹理和背景清晰度。作者建议 0–3，先从低正值试起。 | [参考图](https://civitai.com/images/136774794) |
| `Krea2Sh4rpD3tails.safetensors`<br>[Civitai](https://civitai.com/models/2134096?modelVersionId=3129749) | `0.25–0.50` | `Sh4rpD3tails` | **Sharp Details 锐利细节**<br>突出金属边缘、衣物接缝与发丝等细小轮廓。叠加其他精修时留意过锐的白边。 | [参考图](https://civitai.com/images/136710250) |
| `detailifier_epoch_20.safetensors`<br>[Civitai](https://civitai.com/models/430687?modelVersionId=3151891) | `0.25–0.50` | `d3t41l1f13r` | **Detailifier 摄影细节**<br>偏向高分辨率下的毛发、织物与背景纹理，适合写实照片和动物特写。 | [参考图](https://civitai.com/images/137450808) |
| `Detailer_-_Krea2_project.safetensors`<br>[Civitai](https://civitai.com/models/2790112?modelVersionId=3144156) | `0.25–0.40` | 未列 | **Detailer Beauty 全图精修**<br>增加五官、发丝、织物和物体表面的细节，也会影响背景与整体纹理。 | [参考图](https://civitai.com/images/148753250) |
| `Mrpopo's Krea2 Anime enhanced.safetensors`<br>[Civitai](https://civitai.com/models/2744585?modelVersionId=3087010) | `0.30–0.55` | 未列 | **Mrpopo 动漫增强**<br>强化动漫画面的色彩和细节，适合需要保留清晰轮廓的角色与复杂场景。 | [参考图](https://civitai.com/images/135396511) |
| `Patterns_Krea2_2_c1-st5000.safetensors`<br>[Civitai](https://civitai.com/models/2784868?modelVersionId=3137568) | `0.35–0.60` | `Patt3rns` | **Patterns 纹样装饰**<br>为衣料、首饰、墙面和地板增加重复图案与雕花，适合复杂服设和建筑装饰。 | [参考图](https://civitai.com/images/136943559) |
| `V67_Textures___Brushstrokes_epoch_1.safetensors`<br>[Civitai](https://civitai.com/models/2760529?modelVersionId=3222164) | `0.25–0.50` | `Textured brushstrokes, painterly style` | **V67 手绘笔触**<br>用可见的笔触、颜料堆叠和画布颗粒打破光滑色面，适合人像与油画感插画。 词栏为作者长提示词的开头。 | [参考图](https://civitai.com/images/139503463) |
| `si_(wooupp)_000001000.safetensors`<br>[Civitai](https://civitai.com/models/2767709?modelVersionId=3115551) | `0.35–0.55` | 无需 | **si (wooupp) 场景插画**<br>动漫人物搭配细致的生活街景，带有抓拍感。主要改变画风，不能保证背景更清晰。 主画风槽和细节槽任选一处添加。 | [参考图](https://civitai.com/images/136275020) |
| `zy_BackgroundDetail_K2.safetensors`<br>[Civitai](https://civitai.com/models/633524?modelVersionId=3211112) | `0.30–0.50` | 未列 | **Background Detail 背景细节**<br>给房间、街道和远景增加陈设与纹理，也可能让画面变得拥挤。适合环境叙事。 | [参考图](https://civitai.com/images/139153025) |
| `krea2_Enhancer.safetensors`<br>[Civitai](https://civitai.com/models/2730896?modelVersionId=3070143) | `0.25–0.45` | 未列 | **Krea 2 Enhancer**<br>微调局部清晰度和材质层次，适合细节较多的场景。与锐化类叠加时先降低强度。 | [参考图](https://civitai.com/images/134875118) |
| `skindetails_krea2_loraholic.safetensors`<br>[Civitai](https://civitai.com/models/2682644?modelVersionId=3097834) | `0.15–0.25` | 未列 | **Skin Detail 皮肤细节**<br>表现毛孔与细微肤质，适合写实近景和半写实人像，纯平涂插画可先关闭。 | [参考图](https://civitai.com/images/135715047) |
| `Krea_2_in_real_krea2_3320272_epoch_20.safetensors`<br>[Civitai](https://civitai.com/models/1979448?modelVersionId=3341474) | `0.35–0.60` | `Kani2reR` | **Anime in Real 动漫与实景融合**<br>保留动漫人物线条，背景偏真实摄影。可搭配浅景深和散景，虚化程度随提示词而变。 词栏按该版本样图填写。 | [参考图](https://civitai.com/images/143270212) |

---

<a id="4-可用搭配"></a>

## 🧩 4. 可用搭配

以下 6 组可作为起点，按主画风、光影、细节的顺序逐项尝试。使用光影槽时开启闸口 2，使用细节槽时开启闸口 4。

1. **MJ 高级电影感二次元（百搭耐看）**
   - 主画风　`Midjourney_Niji_KREA2_v1` (`0.55`) + `Krea2Rella_c1-st8000` (`0.40`)
   - 光影　`Moodlit_-_Make_lighting_more_interesting_and_dramatic_epoch_20` (`0.35`) + `Afterlight_v1` (`0.25`)
   - 细节　`Krea2Sh4rpD3tails` (`0.30`)

2. **冷冽夜景 / 古风灯火大片**
   - 主画风　`Guweiz_Krea2_c1-st5000` (`0.60`，提示词带 `guw31z`)
   - 光影　`cobalt-nightglow-lantern-comfy` (`0.40`) + `dramatic_dark_lighting_krea2` (`0.30`)
   - 细节　`Patterns_Krea2_2_c1-st5000` (`0.40`，提示词带 `Patt3rns`)

3. **林间斑驳日光 / 窗边清透日常**
   - 主画风　`ATDAN_c1-st6000` (`0.55`) + `hiten1_c1-st6000` (`0.30`)
   - 光影　`krea2_9d6_komorebeams_v01` (`0.40`) 或 `gobo_shadow_style` (`0.35`)
   - 细节　`Mrpopo's Krea2 Anime enhanced` (`0.35`)

4. **奇幻大空间 / 精致室内**
   - 主画风　`Krea_2_demizu_posuka_style_c1-st4000` (`0.55`) + `si_(wooupp)_000001000` (`0.45`)
   - 光影　`KGodRays` (`0.35`) + `WarmLightSlider-KREA2_v1` (`0.35`)
   - 细节　`zy_BackgroundDetail_K2` (`0.35`)

5. **MJ 梦幻珠光**
   - 主画风　`KREA_MIDJ_1` (`0.40`) + `wlop_c1-st4000` (`0.50`，提示词带 `w10p`)
   - 光影　`aumirageV2` (`0.40`) 或 `opalDream` (`0.40`)
   - 细节　`V67_Textures___Brushstrokes_epoch_1` (`0.35`)

6. **轻盈手绘水彩 / 剧场版动画**
   - 主画风　`AquarelleKrea2` (`0.60`) 或 `Ember_Cel_krea` (`0.65`)
   - 光影　`amber-dusk-anime-comfy` (`0.35`) + `golden-backlit-haze-comfy` (`0.30`)
   - 细节　可不加，或仅加 `Detailer-KREA2` (`0.25`)

### ⚠️ 常见搭配问题

> [!WARNING]
> - **人物轮廓变乱**：先保留一个主画风，再加辅助。厚涂与水彩或赛璐璐同时使用时，优先降低次要画风的强度。
> - **皮肤或背景偏离预期**：平涂插画先关皮肤纹理；需要清晰远景时，减少浅景深提示，比较开关 `Anime in Real` 与 `Afterlight` 的差异。
> - **暗部发黑或高光过曝**：先用一个光源确定方向和色温，再逐项加入环境光；固定种子做比较更容易找出影响最大的模型。

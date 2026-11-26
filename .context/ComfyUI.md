# ComfyUI：本机验证与云端方案

> updated_by: Codex
> updated_at: 2026-12-02

## 目标

在 MacMini M4 上验证 ComfyUI 本机推理路径：**文生图**（Text→Image）与**视频生成 + 视频编辑**（Text→Video + Video Editing）。选型已确定为 ComfyUI Desktop；不评估生成质量，只验证路径可达。当前视频质量虽一般，但符合概念验证目标，**保持现有模型与采样参数，不做画质调优**。

背景：选型对比后确定使用 ComfyUI Desktop，统一验证图像和视频生成/编辑路径。本文档是当前执行和记录依据。

2026-12-02 扩展调研：在保留本机验收基线的前提下，比较阿里云 GPU、Comfy Cloud 官方订阅及商业生图／生视频平台。详见「云端方案调研」；目前只完成调研，尚未开通付费资源或完成云端实测。

前置调研结论（2026-11-30）：

- ComfyUI 对两个目标模型均为**官方原生支持**：
  - SD 3.5 Medium：2024-10 起支持，无需任何插件。
  - Wan2.1-VACE：2025-05 起原生支持（[官方公告](https://blog.comfy.org/p/wan21-vace-native-support-and-ace)），VACE 全部能力（参考主体 R2V、扩图、V2V、MV2V 局部重绘）均有现成节点与模板。
- 有**官方桌面 App（Comfy Desktop）**，macOS Apple Silicon 原生 DMG，自带 Python 环境，零命令行安装。
- 一个本机工具同时覆盖两条路径，GUI 操作。

## 目标硬件

| 项目 | 值 |
|---|---|
| 机型 | MacMini M4（序列号 PY7WHGFY4Q） |
| CPU/GPU | 10 + 10 Core，120 GB/s 内存带宽 |
| 内存 | 32 GB 统一内存 |
| 存储 | 512 GB |

硬件结论按本机实测更新：不能只根据参数量或权重文件体积推断峰值内存。VACE-14B fp16 在本机 MPS 上发生 OOM；初次失败是模板仍在运行 14B 分支，而不是计划选择的 1.3B。随后切换到 1.3B 工作流，已通过文生视频、65 帧视频及参考图生成视频的简单验收。峰值内存与更长视频的性能仍待实测。

## 工具选择：Comfy Desktop（官方桌面版）

| 入口 | 本任务是否使用 |
|---|---|
| Comfy Desktop macOS App（Electron 壳 + 自带 Python 环境） | ✅ 当前本机验证入口 |
| 传统 git clone + python + 浏览器 | ❌ 不使用 |
| 阿里云 GPU / Comfy Cloud / 商业模型服务 | 已调研，尚未执行云端验证 |

形态说明：是 App，但**界面本质是 HTML**——App 内嵌渲染 ComfyUI 网页 UI（节点编辑器），同一界面也可在浏览器访问 `http://localhost:8188`。

下载：

- 官方下载页：https://comfy.org/download/
- macOS arm64 直链：https://download.comfy.org/mac/dmg/arm64

## 模型选择（已选定，2026-11-30）

| 口径 | 模型 | 参数量 | 体积 | 用途 |
|---|---|---|---|---|
| 文生图 | **SD 3.5 Medium** | 2.5B | ~5GB（fp16）+ 文本编码器 | Text→Image |
| 视频生成 + 编辑 | **Wan2.1-VACE-1.3B** | 1.3B | fp16 权重约 4.31GB + 文本编码器 + VAE | Text→Video + 参考主体/扩图/V2V 编辑 |

选型理由（视频侧）：Wan2.1-VACE-1.3B 是当前选择的轻量级生成与编辑模型，避免在 32GB 统一内存机器上使用 14B 权重。

### 实际文件清单（2026-11-30 实测核实）

**SD 3.5 Medium**：模板库**没有** Medium 专属模板（只有 SD 3.5 Large fp8 模板，引导下载 `sd3.5_large_fp8_scaled.safetensors` ~11GB）。官方为 Medium 提供打包 checkpoint，一个文件含全部文本编码器：

| 文件 | 大小 | 目录 |
|---|---|---|
| `sd3.5_medium_incl_clips_t5xxlfp8scaled.safetensors` | ~5.5GB（含 Medium fp8 + clip_g/clip_l/t5xxl fp8） | `models/checkpoints/` |

来源：[Comfy-Org/stable-diffusion-3.5-fp8](https://huggingface.co/Comfy-Org/stable-diffusion-3.5-fp8)；用法见 [官方博客](https://blog.comfy.org/p/sd-35-medium)：放入后打开基础 **Image Generation** 模板即可，无需单独配置 clip/t5。

**Wan2.1-VACE-1.3B**：模板名为 "Wan2.1 VACE *"，引导下载默认是 14B 权重（`wan2.1_vace_14B_fp16.safetensors` 约 34.68GB，已在本机发生 OOM），需改选/手动下载 1.3B，并同时切换匹配的 LoRA。下表按本地文件核对，GB 使用十进制口径：

| 文件 | 大小 | 目录 |
|---|---|---|
| `wan2.1_vace_1.3B_fp16.safetensors` | 4.31GB | `models/diffusion_models/` |
| `Wan21_CausVid_bidirect2_T2V_1_3B_lora_rank32.safetensors`（匹配的加速 LoRA） | 91MB | `models/loras/` |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors`（文本编码器，选 fp8） | 6.74GB | `models/text_encoders/` |
| `wan_2.1_vae.safetensors` | ~250MB | `models/vae/` |

来源：[Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged)；VACE 不需要 clip_vision_h（那是基础版 I2V 用的）。官方 VACE 教程页提示文档在更新（新增 CausVid LoRA 加速），以模板内备注为准。

### 加速手段（路径验证时可开）

1. 本次主模型使用 fp16，文本编码器使用 **UMT5 fp8**；不以未验证的主模型 fp8 变体作为执行依据；
2. 降规格：本次为 480×368，宽高均为 16 的倍数；
3. 缩短帧数：采用 **4n+1**（17、33、49、65…）；初次验证为 17 帧，当前已验证并固定为 **65 帧**；
4. 匹配 **1.3B CausVid LoRA** 后，本次使用 3 步、CFG 1.0；若旁路 LoRA，应重新调整普通采样参数；
5. TeaCache 等加速节点（ComfyUI 有对应自定义节点，非必需，不装）。

## 执行步骤（在 MacMini M4 本机执行）

1. 下载 Comfy Desktop DMG 安装并打开，首次启动自动完成 Python 环境配置。（✅ 已完成，2026-11-30）
2. 文生图：下载 `sd3.5_medium_incl_clips_t5xxlfp8scaled.safetensors` 放入本机共享模型目录 `~/ComfyUI-Shared/models/checkpoints/`，打开基础 **Image Generation** 模板，在 Load Checkpoint 节点选该文件，输入任意 Prompt 生成一张图 —— 文生图闭环。（⏸ 暂停中，见下文「当前状态」）
3. 视频生成：使用已保存的 `VACE_1.3B_MacMini_32GB` 工作流（文件 `VACE_1.3B_MacMini_32GB.json`）。该工作流使用 VACE-1.3B、匹配的 1.3B CausVid LoRA（强度 0.7）、UMT5 fp8；`WanVaceToVideo` 为 480×368、65 帧、batch 1；KSampler 为 3 步、CFG 1.0；`Create Video` 为 16 fps，只保存 MP4。不要把主模型或 LoRA 换回 14B 分支。缺失模型时按 ComfyUI 提示手动下载到相应目录。
4. 参考图生成视频：在同一工作流中添加的 **Load Image** 节点上传参考图，其 `IMAGE` 输出已连接到 `WanVaceToVideo.reference_image`；配合 Prompt 描述动作、场景和镜头后运行。**已通过简单验收**，无需更换模板。Control Video / Inpainting / Outpainting 等其他编辑能力尚未验证。

本机安装目录为 `/Users/theresa/ComfyUI-Installs/ComfyUI/ComfyUI/`；共享模型位于 `/Users/theresa/ComfyUI-Shared/models/`，生成产物位于 `/Users/theresa/ComfyUI-Shared/output/`。当前工作流文件为：

```text
/Users/theresa/ComfyUI-Installs/ComfyUI/ComfyUI/user/default/workflows/VACE_1.3B_MacMini_32GB.json
```

同目录中的 `video_wan_vace_1_3B_t2v_mac32gb.json` 是早期导入副本；`video_wan_vace_14B_before_fix.json` 是原 14B 备份。后续继续使用当前工作流。

### 视频生成验证记录（2026-11-30）

- 初次失败：实际执行链路为 14B 主模型 + 14B CausVid LoRA + UMT5 fp16；画布中的 1.3B 分支处于旁路，输出未接入采样器。MPS 已分配 35.33GiB，再申请 1.77GiB 时超过 36.27GiB 分配上限，在 KSampler 自注意力阶段报错。
- 修正：在实际执行链路中换成上表的 1.3B 主模型、匹配 LoRA 与 fp8 编码器，移除多余模型分支并检查连线，保留模型下载信息。用户手动下载缺失模型。
- 初次验收：用户确认「生成成功，简单验收通过」，17 帧文生视频路径可达。
- 时长验证：将 `WanVaceToVideo.length` 从 17 改为 65，保持 16 fps 和原采样参数，用户确认生成结果没有问题。
- 参考图验证：新增 `Load Image`（节点 118），其 `IMAGE` 输出连接到 `WanVaceToVideo`（节点 49）的 `reference_image`。后台任务 `934cc86e-3f70-4b36-9a5c-22316b5c3d4f` 状态为 `success`，用户确认「验证通过」。本次实际输入为 `avatar-独角兽.jpg`。

| 验证 | 产物 | 帧数 / 帧率 / 时长 | 结果 |
|---|---|---|---|
| 初次文生视频 | `video/ComfyUI_00001_.mp4` | 17 / 16 fps / 约 1.06 秒 | 简单验收通过 |
| 增加生成帧数 | `video/ComfyUI_00002_.mp4` | 65 / 16 fps / 4.0625 秒 | 验收通过 |
| 后续更换 Prompt | `video/ComfyUI_00003_.mp4` | 65 / 16 fps / 4.0625 秒 | 后台执行成功 |
| 参考图生成视频 | `video/ComfyUI_00004_.mp4` | 65 / 16 fps / 4.0625 秒 | 后台执行成功、用户验收通过 |

表中产物路径相对于 `/Users/theresa/ComfyUI-Shared/output/`。第 2～4 次的尺寸、帧数、帧率和时长已从本机 ComfyUI `/history` 元数据核实；第 2 次界面耗时为 422.42 秒，第 3 次为 423.20 秒。这些结果证明执行路径可达，不代表画质、参考主体一致性或峰值内存已完成专项评估。

## 当前工作流的结构与使用

### Node、Group 与连线

- **Node** 是有输入、输出及参数的计算单元；`MarkdownNote` 属于说明节点，不参与生成。
- **Group** 是画布上的视觉分组，边框和名称不执行计算，也不决定执行顺序。例如 `Save Video(Mp4)` Group 包含 `Create Video` 与 `Save Video` 两个 Node。
- 连线表达数据依赖，通常左侧为输入、右侧为输出。一个节点可以有多个输入和输出，同一输出可以供多个下游使用；当前普通输入端口连接一个来源。执行关系由连线决定。
- 按用户要求已删除 `SaveAnimatedWEBP` 节点及 WebP 分组，以及 `KSampler Setting`、`About Video Size` 两个说明节点；目标产物只有 MP4。

### Sampling & Decoding：从内部表示生成图像帧

当前主链路如下；模型和 Prompt 是两类输入，参考图是新增的可选条件：

```mermaid
flowchart TD
    model[Load Diffusion Model: VACE] -->|MODEL| lora[Load LoRA]
    text[Load CLIP: UMT5] -->|CLIP| lora
    lora -->|MODEL| sampling[ModelSamplingSD3]
    lora -->|CLIP| prompt[正向 / 负向 Prompt 编码]
    prompt -->|Conditioning| vace[WanVaceToVideo]
    image[Load Image] -->|reference_image| vace
    vae[Load VAE] --> vace
    sampling -->|MODEL| sampler[KSampler]
    vace -->|正负条件 + 初始 latent| sampler
    vace -->|trim_latent| trim[Trim Video Latent]
    sampler -->|LATENT| trim
    trim -->|LATENT| decode[VAE Decode]
    vae --> decode
    decode -->|IMAGE| create[Create Video]
    create -->|VIDEO| save[Save Video: MP4]
```

补充依赖：`Load VAE` 同时供 `WanVaceToVideo` 和 `VAE Decode` 使用；`WanVaceToVideo` 输出正/负条件、初始 latent 给 `KSampler`，并输出 `trim_latent` 给 `Trim Video Latent`。

| Sampling & Decoding 中的节点 | 意义 | 当前设置 |
|---|---|---|
| `ModelSamplingSD3` | 调整模型的采样时间／噪声级别分布；名字不表示主模型被换成 SD3 | shift 8 |
| `WanVaceToVideo` | 准备 VACE 条件和初始 latent，确定尺寸、生成帧数及 batch，并接收可选参考图／控制视频 | 480×368、length 65、batch 1、strength 1 |
| `KSampler` | 调用生成模型迭代去噪，在 latent 空间中生成视频内容 | seed 0 固定、steps 3、CFG 1、uni_pc、simple、denoise 1 |
| `Trim Video Latent` | 按上游 `trim_latent` 裁去开头附加的参考 latent | 无参考图时裁剪量为 0；有参考图时由上游自动提供，需保留连线 |
| `VAE Decode` | 使用匹配的 VAE 把生成的 latent 解码为普通图像帧 | `wan_2.1_vae.safetensors` |

`KSampler` 中，seed 决定随机噪声；steps 决定去噪迭代次数；CFG 控制文本引导强度；sampler 和 scheduler 决定采样算法及噪声步进安排；denoise 控制使用的去噪范围。当前 CausVid 配置使用 3 steps、CFG 1，不把“增加步数”作为必然改善画质的操作。

**Latent** 指模型内部的潜在表示，是包含空间与时间信息的数字张量，可理解成用于生成的压缩画面表示，不能直接当作图片播放。

**VAE** 是 Variational Autoencoder（变分自编码器），负责图像与 latent 之间的转换：`VAE Encode` 将图像编码为 latent，`VAE Decode` 将 latent 解码为图像。当前参考图也会在 `WanVaceToVideo` 内经 VAE 编码，因此 VAE 同时用于输入参考和输出解码。

### 模型、文本编码器与 LoRA 的分工

基础组件应按兼容关系一起选择，而不只选择主模型和 VAE：

| 组件 | 当前文件 | 职责 |
|---|---|---|
| 主生成模型 | `wan2.1_vace_1.3B_fp16.safetensors` | 在采样过程中根据文字／视觉条件生成视频 latent |
| 文本编码器 | `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | 把 Prompt 编码为生成模型使用的文字条件 |
| VAE | `wan_2.1_vae.safetensors` | 在图像和 Wan latent 之间转换 |

`Load CLIP` 加载的是文本编码器，Prompt 文字填在后面的 `CLIP Text Encode` 节点中。CLIP 原名为 Contrastive Language–Image Pre-training；ComfyUI 沿用 `CLIP` 接口名来承载多种文本编码器，此处实际加载 **UMT5-XXL**。

文本编码器输出必须与主生成模型兼容，VAE 也必须匹配主模型的 latent 格式。可以选择受支持的精度版本，但不能任意替换编码器架构；主模型 FP16、UMT5 FP8 不要求精度相同，当前组合已实测通过。

**LoRA** 是 Low-Rank Adaptation（低秩适配），以少量额外参数表示对基础模型权重的调整，可理解成模型补丁。**CausVid LoRA** 将蒸馏得到的少步生成能力以 LoRA 形式应用到模型；当前 `bidirect2_T2V_1_3B` 文件是提取的加速补丁，不代表整个工作流采用了 CausVid 的完整流式生成方案。

当前保留通用 `Load LoRA` 节点，是便于复用的默认接法：

- `MODEL` 与 `CLIP` 是独立通道，不会合并成一个模型；节点分别应用 LoRA 中匹配的生成模型／文本编码器补丁。
- 已检查本地 CausVid 文件：权重名称全部属于 `diffusion_model`，没有文本编码器补丁。因此当前只修改 VACE，UMT5 经过节点继续传递；`strength_model = 0.7` 有效，`strength_clip = 1` 对这个文件没有实际影响。
- 某些其他 LoRA 同时包含两侧补丁，使用通用节点能避免漏掉文本编码器部分。具体应用哪些补丁及其强度取决于文件与用途。
- 当前也可以换成 `LoraLoaderModelOnly`，让 UMT5 直接连接正向和负向 Prompt 编码节点；普通 `Load LoRA` 的 `clip` 是必填输入，不能仅拔掉该输入。本次保留已验证的通用节点和原连线。
- 数据流向是“文本编码器 → LoRA → Prompt 编码节点”；Prompt 文字本身不会经过 LoRA 节点。

### 视频时长：生成帧数与播放帧率

时长约等于 `WanVaceToVideo.length ÷ Create Video.fps`：

| length | fps | 输出时长 |
|---|---|---|
| 17 | 16 | 1.0625 秒（初次验证） |
| 65 | 16 | 4.0625 秒（当前设置） |

要生成更多动作内容，应增加 `length`，让模型生成更多帧。只降低 fps 会放慢同一批已有画面的播放，不会生成新的动作。当前采用 65 帧即可，无需精确 4 秒；在 Prompt 中写“4 秒、24fps”不会替代节点中的实际帧数和帧率设置。

### reference_image 的使用（已验证）

1. 在 `Load Image` 节点点击 **Upload**，选择参考图；也可以选择已上传的图片。
2. 保持 `Load Image.IMAGE → WanVaceToVideo.reference_image` 的连接。本次 `MASK` 输出不使用，`control_video` 和 `control_masks` 仍未连接。
3. 用正向 Prompt 描述需要的场景、动作及镜头。参考图提供人物／物体外观等视觉条件，不保证作为输出视频的第一帧，也不保证精确复现主体。
4. 保持原生成参数运行，产物由 `Create Video → Save Video` 保存为 MP4。

当前节点实现会取第一张参考图，按目标宽高做缩放和居中裁剪，再通过 VAE 编码；无需额外添加 VAE Encode 或文本编码节点。参考图与目标宽高比不同时，画面边缘可能被裁掉。

参考 latent 会被加到生成序列前部；`WanVaceToVideo.trim_latent → Trim Video Latent.trim_amount` 会在解码前去掉这部分。因此界面中 `Trim Video Latent` 的旧 widget 值即使显示 0，运行时也应以上游连线传入的值为准，不要删除该节点。最终已验证产物仍为 65 帧、4.0625 秒。

### 工作流 JSON 与 DSL

ComfyUI 工作流可以用 JSON 声明节点、参数与依赖关系，不要求手动拖动，也无需通过脚本模拟鼠标操作。Desktop 中从 **Graph 下拉菜单**导出：

| 导出方式 | 内容与用途 |
|---|---|
| `Export` | 编辑器工作流 JSON，含节点、连线、画布位置、Group 等，适合保存和恢复画布 |
| `Export (API)` | 执行图 JSON，以节点 ID 为键，包含 `class_type`、`inputs` 等，适合程序化构建和提交生成任务 |

API 格式中 `["118", 0]` 表示“节点 118 的第 0 个输出”，例如 `reference_image` 以此引用 `Load Image` 的 `IMAGE`。普通参数直接写入 `inputs`。这是数据依赖声明，不是模拟 GUI 操作。

两种格式描述同一工作流的不同侧面：工作流 JSON 可转换为 API 执行图；API 图也可借助节点定义重建功能图并自动布局，但原来的位置、Group 和说明信息不能仅从 API 图完整还原。实际端口／参数结构仍需与本机节点版本一致。

## 云端方案调研（2026-12-02）

### 比较前提与结论

本机基线保持不变：VACE-1.3B + CausVid 1.3B LoRA + UMT5 fp8 + Wan2.1 VAE，480×368、65 帧、16 fps、3 步，只输出 MP4。两次文生视频实测约 **422～423 秒／条**，即约 7 分钟生成 4.06 秒视频。

| 路径 | 可行性与适用目标 | 费用口径 | 当前速度证据 |
|---|---|---|---|
| 阿里云租 GPU，运行 ComfyUI | 可迁移现有 JSON 与模型；适合保留参数控制和后续程序化调用 | GPU 实例时长 + 存储／网络等 | 当前工作流未在阿里云实测 |
| Comfy Cloud 官方订阅 | 保留节点工作流，平台托管 GPU；需确认全部模型及 LoRA 可用 | 订阅包含积分，执行消耗积分，可充值 | 官方有其他模板的消耗示例，无当前工作流的同条件测速 |
| 其他平台网页 Plan | 可直接生图／生视频，但不能据此认定可导入当前 ComfyUI JSON | 订阅积分，模型／时长／分辨率决定消耗 | 不同模型可为十几秒至数分钟；网页排队另计 |
| 本机 ComfyUI + Partner Nodes | 保留 ComfyUI 编排，调用商业模型；需另建相应模型分支 | 按调用消耗 Comfy Credits | 取决于商业模型服务，当前未实测 |

**建议验证顺序**：先尝试 Comfy Cloud 免费额度并检查模型清单；同时检查阿里云 PAI DSW 试用资格。若目标是比较商业模型成片，再用网页免费额度或 Partner Nodes。迁移同一工作流与换模型应分别验收，避免把模型差异当作 GPU 加速效果。

### 1. 阿里云 GPU：迁移现有工作流

可选 GPU ECS 自建环境，或 PAI DSW／EAS。阿里云已有 [ComfyUI 视频生成部署教程](https://help.aliyun.com/zh/pai/use-comfyui-to-deploy-an-ai-video-generation-model-service)，支持 WebUI、工作流导入和 API。对当前小模型，建议先试 **单张 A10 24GB**；这是待验证的起点，不是已确认的显存／速度保证。教程中的 EAS 部署每个 ComfyUI 进程仅使用一张 GPU，购买多卡不能直接加速这一条任务。

价格参考：[PAI 免费试用指南](https://help.aliyun.com/zh/pai/product-overview/free-trial-guide) 列出的 EAS `ecs.gn7i-c8g1.2xlarge.limit`（A10）为 **¥10.50／小时**。它是指定产品／规格的页面价格，**不是 ECS 或 DSW 的统一报价**；地域、库存、计费方式及购买时控制台价格需另核实。

以 ¥10.50／小时做预算敏感性计算：

| 假设单条占用 GPU 时间 | 对应计算费 |
|---|---|
| 30 秒 | 约 ¥0.09 |
| 60 秒 | 约 ¥0.18 |
| 120 秒 | 约 ¥0.35 |

上表时间是**假设值，不是 A10 测速或性能预测**。实际单条成本应按整次会话计算：`实例时价 × 总计费小时 ÷ 成功产物数`，再加存储与网络费用。部署、模型下载／加载及闲置时间都会摊入成本；EAS 公共实例拉起即计费，即使没有调用。停止计算资源后，持久存储等可能继续收费。

**免费试用**：同一官方指南目前列出 DSW 750 CU-Hour、有效期 3 个月、每月发放 250 CU-Hour。A10 规格 `ecs.gn7i-c8g1.2xlarge` 消耗 6.991 CU／小时，合计约 **107.28 小时实际运行时间**，不是 750 GPU 小时。EAS 则有 **¥500、有效期 1 个月**的试用抵扣金。均需满足领取资格，并受地域和库存限制，以账号控制台为准。

迁移时使用已验收工作流，核对四个模型文件、LoRA 强度、参考图路径及 MP4 输出节点；匹配 ComfyUI 版本。先测首次运行与模型驻留后的重复运行，再决定是否长期租用。

### 2. Comfy Cloud 官方 Plan

[官方定价页](https://comfy.org/pricing) 当前列价如下；美元保留原币种：

| Plan | 按月付费 | 年付折合／月 | 年付总积分 ÷ 12 |
|---|---|---|---|
| Standard | $20 | $16（$192／年） | 4,200 |
| Creator | $35 | $28（$336／年） | 7,400 |
| Pro | $100 | $80（$960／年） | 21,100 |

最后一列用于预算比较；年付积分一次发放全年额度。执行消耗积分，编辑画布不收费，订阅并非无限生成。平台标示 Blackwell RTX PRO 6000、96GB 显存；Standard／Creator 单次上限 30 分钟，Pro 为 60 分钟。

官方 [VACE-1.3B 模型页](https://comfy.org/hub/models/local/wan2-1-vace-1-3b-fp16/) 列出了云端入口；**当前 CausVid 1.3B LoRA 及其他文件是否全部预装尚未核实**。全部可用时先试 Standard；需要导入模型／LoRA 时，定价页列出的权限从 Creator 起提供。

官方消耗示例约 **11 积分／条**，按 Standard 月付预算摊算约 **$0.052／条**。该示例是 Wan2.2 图生视频、640×640、81 帧、18 fps、4 步，**不是本机 VACE 工作流的价格或测速**；不可据此承诺具体加速倍数。Custom Build 的 GPU／存储报价也应与普通模板消耗分别核算。

**免费试用**：Google 注册的新用户可获得 **5 次运行，每次最长 10 分钟**。先核对完整模型依赖；若缺少须导入的 LoRA，免费 Standard 权限可能无法复现当前基线。

### 3. 其他生图／生视频 Plan

以下为网页套餐参考，模型与当前 VACE 不同。平台积分互不通用，网页会员也不能直接视为 ComfyUI API 额度。

| 平台 | 常规价格参考 | 积分与用量参考 | 免费入口 |
|---|---|---|---|
| [即梦](https://jimeng.jianying.com/) | 基础连续包月 ¥69；标准连续包月 ¥199 | 725／2,210 积分每月；消耗取决于模型和输出设置 | 页面列明每日登录赠送积分，数量及可用模型以账号为准 |
| [Runway](https://runway.com/pricing) | Standard 月付 $15；年付 $144，折合 $12／月 | 625 积分／月；全部用于 Gen-4.5 约 10 条 5 秒视频，或 Gen-4 1080p 约 78 张图 | 125 积分一次性额度，可用模型有限 |
| [Pika](https://pika.art/pricing) | Starter 月付 $10；Creator 月付 $35 | 600／2,600 积分每月；按具体模型核算条数 | Free 每月 0 积分、需买积分包，不能把免费账号当作免费生成额度 |

**首期优惠与续费分开看**：本次即梦页面显示基础连续包月首月 ¥33、续费 ¥69，标准首月 ¥100、续费 ¥199。Pika 页面显示年付首年 Starter $84、Creator $264.60，之后分别按 $96／$336 每年续费。优惠可能变化，购买时以结算页为准；不将限时“无限生成”权益纳入长期预算。

**速度参考**：[Runway 官方 API 测试](https://dev.runwayml.com/learn/fastest-ai-video-generation-apis) 中，Gen-4 Turbo 生成 5 秒 720p 图生视频的中位耗时约 **14 秒**；Seedance 2.5 约 **2 分 22 秒**。这是供应商对其 API 的测试，使用不同模型与设置；不代表网页排队时间，也不能作为当前 VACE 工作流的对照测速。即梦、Pika 暂无本次可比条件的实测。

### 4. 继续使用 ComfyUI，按次调用商业模型

通过 [Partner Nodes](https://docs.comfy.org/tutorials/partner-nodes/overview) 可在本机 ComfyUI 编排商业模型调用，无需先租 GPU 或购买 Comfy Cloud 订阅；需要 Comfy 账号及相应积分。此时推理由服务端执行。它是换用模型的方案，不能直接替代 VACE 节点并沿用全部采样参数。

[官方计费说明](https://support.comfy.org/articles/1982697177-partner-nodes-pricing) 为 **211 Comfy Credits = $1**；[节点价格表](https://docs.comfy.org/tutorials/partner-nodes/pricing) 示例：

| 调用 | 积分 | 换算美元 |
|---|---|---|
| FLUX.1 Kontext Pro 生图 | 8.44／张 | $0.04／张 |
| Kling 2.5 Turbo，pro，5 秒 | 73.85／条 | $0.35／条 |
| Kling 3.0，720p、无声、5 秒 | 17.72／秒 × 5 | 约 $0.42／条 |

以上只含相应节点调用，不含同一工作流的其他付费节点；分辨率、时长、音频及参考输入可能改变价格。[Runway API FAQ](https://help.runwayml.com/hc/en-us/articles/50683115755155-Runway-API-FAQs) 和 Pika 定价页均区分网页与 API 计费；购买网站会员不能据此抵扣 Partner Nodes 调用。

### 后续验证记录口径

目前没有云端实测，也未领取试用或订阅。若开展验证，记录：平台／GPU、完整模型文件、节点版本、相同 Prompt／参考图／seed、尺寸／帧数／步数、首次及重复运行耗时、排队时间、实际扣费与 MP4 产物。价格数据是 **2026-12-02 的调研快照**，购买前重核。

## 插曲：MiniMax H3 验证后放弃（2026-11-30）

执行中曾尝试 MiniMax H3（ComfyUI 原生支持的开源全模态视频模型，2026-08 发布权重），生成极慢，排查后放弃：

- H3 为 **33.1B** dense DiT + **Qwen3-VL-32B** 文本条件器。ComfyUI 官方剪枝版（~20B）最小量化 W6A8（transformer 16GB）跑最小规格片段也需 **~44GB** 内存（BF16 ~107GB、FP8/INT8 ~61GB），全部超过本机 32GB 统一内存上限，推理靠 SSD swap，慢是内存不足所致，不属可调优范畴。
- 参考：[willitrun.ai 的 H3 硬件兼容性评估](https://willitrunai.com/video-models/minimax-h3)，24GB 级硬件全精度判 F（不可运行）。
- 结论：本机不可运行，维持 Wan2.1-VACE-1.3B 选型。已下载的 H3 权重（`models/diffusion_models/`、`models/text_encoders/` 下 minimax_h3 / qwen3_vl 相关文件）待清理。
- 附带：H3 开源协议为区域限制版（不覆盖美/欧/英/韩），不宜作为长期选型。

## 当前状态（2026-12-02）

- Comfy Desktop 已安装，当前选型为 ComfyUI。
- Wan2.1-VACE-1.3B 文生视频：**简单验收通过**（MacMini M4 本机；VACE-1.3B fp16 + 对应 CausVid 1.3B LoRA + UMT5 fp8 + Wan2.1 VAE；当前 480×368、65 帧、16 fps、3 步、CFG 1）。保持现有质量和参数。
- 参考图生成视频：**验收通过**，在同一工作流中使用 `Load Image → reference_image`，产物为 `ComfyUI_00004_.mp4`。这证明参考图分支可执行，不代表所有编辑模式或主体一致性已完成评估。
- 工作流只保留 MP4 输出，已删除 WebP 输出及两个无执行作用的说明节点；`Trim Video Latent` 保留。
- 之前的失败记录为误跑 VACE-14B fp16 分支导致 MPS OOM；已另存并载入 1.3B 工作流，避免大小模型分支混淆。
- SD 3.5 Medium 文生图仍暂停；VACE 的参考图生成视频已完成本次编辑类路径验收，扩图、V2V 和局部重绘尚未验证。
- MiniMax H3 已放弃，相关权重待清理。
- 云端变种方案已完成初步调研：阿里云 GPU、Comfy Cloud 及商业模型服务均有可行路径；价格和免费试用见「云端方案调研」，实际速度及当前工作流的云端兼容性待验证。

## 验收标准

必须同时满足：

1. SD 3.5 Medium 在本机完成一次 Text→Image 推理。
2. VACE-1.3B 在本机完成一次 Text→Video 推理（**已简单验收通过**；时长/画质不限）。
3. VACE-1.3B 在本机完成一次**编辑类**推理（参考主体或扩图任一，效果不限）：**参考图生成视频已通过**。
4. 形成路径验证记录：模型名、执行方式、各一次推理的截图或产物。**视频侧已记录工作流与 MP4 产物；文生图侧待恢复验证**。

## 存疑点（验收前需注意）

- VACE 模板默认分支为 14B；显示 1.3B 预设节点不代表其已启用、已接线或模型已下载。优先复用本次修正工作流。
- UMT5 fp8 与 VACE-1.3B fp16 的当前组合已通过本次简单生成验收；其他精度组合、速度及峰值内存仍未验证。
- VACE 模板默认参数面向 NVIDIA 显卡，帧数/分辨率需按上文加速手段下调，避免在 M4 上跑默认 81 帧 720p。

## 边界（非目标）

- 不评估生成质量、不做模型横评。
- 本机验收不依赖云服务；云端扩展目前仅调研。GPU 租用只比较阿里云，不讨论其他 GPU 云厂商。
- 不安装非必需的自定义节点（custom nodes）；除非官方模板依赖，否则保持原生。
- 本任务未分配白板节点编号，如需回写白板再补。

## 参考来源

- [Comfy Desktop 官方下载页](https://comfy.org/download/)
- [Comfy Desktop 安装文档](https://docs.comfy.org/installation/desktop/overview)
- [ComfyUI 官方博客：Wan2.1-VACE 原生支持（2025-05）](https://blog.comfy.org/p/wan21-vace-native-support-and-ace)
- [ComfyUI SD3 官方示例页（含 SD 3.5 Medium 权重说明）](https://comfyanonymous.github.io/ComfyUI_examples/sd3/)
- [VACE 官方仓库（能力清单 R2V/V2V/MV2V、Apache-2.0）](https://github.com/ali-vilab/VACE)
- [Wan2.1-VACE-1.3B 模型页](https://huggingface.co/Wan-AI/Wan2.1-VACE-1.3B)
- [ComfyUI 官方 VACE 教程](https://docs.comfy.org/tutorials/video/wan/vace)
- [ComfyUI 原生 Wan 节点实现（含参考图处理与 latent 裁剪）](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_wan.py)
- [ComfyUI LoRA 加载与补丁实现](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy/sd.py)
- [LoRA 论文：Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [CausVid 官方仓库](https://github.com/tianweiy/CausVid)
- [Kijai WanVideo 模型与 CausVid LoRA 文件](https://huggingface.co/Kijai/WanVideo_comfy)
- [Wan2.1 VACE ComfyUI 教程](https://www.stablediffusiontutorials.com/2025/05/vace-model.html)

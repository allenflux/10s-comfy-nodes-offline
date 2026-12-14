# 10S-Comfy-nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [⏱️ Latent Motion Retime](#node-21) | `LatentMotionRetime` | 1 / 4 | `LATENT` |
| [⚡ Latent Motion Sharpener](#node-22) | `LatentMotionSharpener` | 1 / 4 | `LATENT` |
| [🎞️ Latent Temporal Upsampler](#node-23) | `LatentTemporalUpsampler` | 3 / 6 | `LATENT` |
| [🎵 Audio Latent Stretch](#node-24) | `AudioLatentStretch` | 3 / 1 | `LATENT` |
| [👻 Latent Temporal Inpainter](#node-25) | `LatentTemporalInpainter` | 1 / 6 | `LATENT` |
| [🔀 Latent Cross Fade Auto Concat](#node-26) | `LatentCrossFadeAutoConcat` | 2 / 4 | `LATENT` |
| [🎚️ LTX LoRA Stack (AV)](#node-27) | `LTXLoraStackAV` | 2 / 48 | `MODEL` |
| [🌀 Echo DMD Sampler](#node-28) | `EchoDMDSampler` | 0 / 0 | `SAMPLER` |
| [🌀 Echo DMD Sigma Remap](#node-29) | `EchoDMDSigmaRemap` | 2 / 0 | `SIGMAS` |
| [🌀 Echo DMD Sigmas](#node-30) | `EchoDMDSigmas` | 2 / 0 | `SIGMAS` |

<a name="node-21"></a>

### ⏱️ Latent Motion Retime

工作流标识 `LatentMotionRetime`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Latent Motion Retime"]
    A["latent · LATENT"] -->|必填| N
    B["source_fps · FLOAT<br/>target_fps · FLOAT<br/>strength · FLOAT<br/>manual_scale · FLOAT"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `source_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 可选 | `target_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `manual_scale` | `FLOAT` | 0.0 ～ 2.0 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-22"></a>

### ⚡ Latent Motion Sharpener

工作流标识 `LatentMotionSharpener`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Latent Motion Sharpener"]
    A["latent · LATENT"] -->|必填| N
    B["base_sharpen · FLOAT<br/>motion_sharpen · FLOAT<br/>motion_thresh · FLOAT<br/>temporal_smooth_mask · BOOLEAN"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `base_sharpen` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `motion_sharpen` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `motion_thresh` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `temporal_smooth_mask` | `BOOLEAN` | 布尔值 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-23"></a>

### 🎞️ Latent Temporal Upsampler

工作流标识 `LatentTemporalUpsampler`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Latent Temporal Upsampler"]
    A["latent · LATENT<br/>source_fps · FLOAT<br/>target_fps · FLOAT"] -->|必填| N
    B["interp_mode · COMBO<br/>auto_retime · BOOLEAN<br/>motion_scale · FLOAT<br/>spatial_sharpen · FLOAT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `source_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `target_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 可选 | `interp_mode` | `COMBO` | 下拉选项 |
| 可选 | `auto_retime` | `BOOLEAN` | 布尔值 |
| 可选 | `motion_scale` | `FLOAT` | 0.0 ～ 3.0 |
| 可选 | `spatial_sharpen` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `ltx_safe` | `BOOLEAN` | 布尔值 |
| 可选 | `override_frames` | `INT` | 0 ～ 4096 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-24"></a>

### 🎵 Audio Latent Stretch

工作流标识 `AudioLatentStretch`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Audio Latent Stretch"]
    A["audio_latent · LATENT<br/>source_fps · FLOAT<br/>target_fps · FLOAT"] -->|必填| N
    B["interp_mode · COMBO"] -->|可选| N
    N -->|输出| Z["audio_latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio_latent` | `LATENT` | 潜空间样本 |
| 必填 | `source_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `target_fps` | `FLOAT` | 1.0 ～ 120.0 |
| 可选 | `interp_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `audio_latent` | `LATENT` | 潜空间样本 |

<a name="node-25"></a>

### 👻 Latent Temporal Inpainter

工作流标识 `LatentTemporalInpainter`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Latent Temporal Inpainter"]
    A["latent · LATENT"] -->|必填| N
    B["anchor_sigma · FLOAT<br/>ghost_sigma · FLOAT<br/>score_gamma · FLOAT<br/>anchor_blend · FLOAT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `anchor_sigma` | `FLOAT` | 0.0 ～ 0.3 |
| 可选 | `ghost_sigma` | `FLOAT` | 0.05 ～ 0.8 |
| 可选 | `score_gamma` | `FLOAT` | 0.01 ～ 5.0 |
| 可选 | `anchor_blend` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `seed` | `INT` | 整数 |
| 可选 | `debug_scores` | `BOOLEAN` | 布尔值 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-26"></a>

### 🔀 Latent Cross Fade Auto Concat

工作流标识 `LatentCrossFadeAutoConcat`　·　菜单 `10S Nodes/Latents`

```mermaid
flowchart LR
    N["Latent Cross Fade Auto Concat"]
    A["frames_0 · LATENT<br/>frames_1 · LATENT"] -->|必填| N
    B["match_spatial · BOOLEAN<br/>interpolate_mode · COMBO<br/>cross_fade_frames · INT<br/>fade_curve · COMBO"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `frames_0` | `LATENT` | 潜空间样本 |
| 必填 | `frames_1` | `LATENT` | 潜空间样本 |
| 可选 | `match_spatial` | `BOOLEAN` | 布尔值 |
| 可选 | `interpolate_mode` | `COMBO` | 下拉选项 |
| 可选 | `cross_fade_frames` | `INT` | 0 ～ 24 |
| 可选 | `fade_curve` | `COMBO` | 下拉选项 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-27"></a>

### 🎚️ LTX LoRA Stack (AV)

工作流标识 `LTXLoraStackAV`　·　菜单 `10S Nodes/LoRA`

```mermaid
flowchart LR
    N["LTX LoRA Stack (AV)"]
    A["model · MODEL<br/>num_loras · INT"] -->|必填| N
    B["lora_1 · COMBO<br/>strength_1 · FLOAT<br/>audio_weight_1 · FLOAT<br/>video_weight_1 · FLOAT<br/>另有 44 项"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `num_loras` | `INT` | 1 ～ 12 |
| 可选 | `lora_1` | `COMBO` | 下拉选项 |
| 可选 | `strength_1` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_2` | `COMBO` | 下拉选项 |
| 可选 | `strength_2` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_3` | `COMBO` | 下拉选项 |
| 可选 | `strength_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_4` | `COMBO` | 下拉选项 |
| 可选 | `strength_4` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_4` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_4` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_5` | `COMBO` | 下拉选项 |
| 可选 | `strength_5` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_5` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_5` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_6` | `COMBO` | 下拉选项 |
| 可选 | `strength_6` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_6` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_6` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_7` | `COMBO` | 下拉选项 |
| 可选 | `strength_7` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_7` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_7` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_8` | `COMBO` | 下拉选项 |
| 可选 | `strength_8` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_8` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_8` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_9` | `COMBO` | 下拉选项 |
| 可选 | `strength_9` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_9` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_9` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_10` | `COMBO` | 下拉选项 |
| 可选 | `strength_10` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_10` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_10` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_11` | `COMBO` | 下拉选项 |
| 可选 | `strength_11` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_11` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_11` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_12` | `COMBO` | 下拉选项 |
| 可选 | `strength_12` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `audio_weight_12` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `video_weight_12` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-28"></a>

### 🌀 Echo DMD Sampler

工作流标识 `EchoDMDSampler`　·　菜单 `10S Nodes/Sampling`

```mermaid
flowchart LR
    N["Echo DMD Sampler"]
    N -->|输出| Z["sampler · SAMPLER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `sampler` | `SAMPLER` | 采样器 |

<a name="node-29"></a>

### 🌀 Echo DMD Sigma Remap

工作流标识 `EchoDMDSigmaRemap`　·　菜单 `10S Nodes/Sampling`

```mermaid
flowchart LR
    N["Echo DMD Sigma Remap"]
    A["sigmas · SIGMAS<br/>method · COMBO"] -->|必填| N
    N -->|输出| Z["sigmas · SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `method` | `COMBO` | `interpolate` / `nearest` / `none` |
| 输出 1 | `sigmas` | `SIGMAS` | 噪声强度序列 |

<a name="node-30"></a>

### 🌀 Echo DMD Sigmas

工作流标识 `EchoDMDSigmas`　·　菜单 `10S Nodes/Sampling`

```mermaid
flowchart LR
    N["Echo DMD Sigmas"]
    A["preset · COMBO<br/>custom_sigmas · STRING"] -->|必填| N
    N -->|输出| Z["sigmas · SIGMAS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `custom_sigmas` | `STRING` | 文本 |
| 输出 1 | `sigmas` | `SIGMAS` | 噪声强度序列 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

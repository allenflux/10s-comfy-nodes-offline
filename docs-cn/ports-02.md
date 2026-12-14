# 10S-Comfy-nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🔍 LTX Face Detector](#node-11) | `LTXFaceDetector` | 1 / 3 | `STRING` |
| [🔍 LTX Model Inspector](#node-12) | `LTXModelInspector` | 1 / 7 | `MODEL` |
| [🧑 LTX Face Identity Reinforcer](#node-13) | `LTXFaceIdentityReinforcer` | 4 / 10 | `MODEL` |
| [🧠 LTX Likeness Semantic Clamp](#node-14) | `LTXLikenessSemanticClamp` | 4 / 11 | `MODEL` |
| [🧬 LTX Likeness Guide](#node-15) | `LTXLikenessGuide` | 5 / 13 | `CONDITIONING` · `LATENT` · `REFERENCE_INFO` |
| [🎬 LTX Reference Sequence](#node-16) | `LTXReferenceSequenceConditioning` | 3 / 6 | `MODEL` |
| [🎴 LTX Reference Conditioning](#node-17) | `LTXReferenceConditioning` | 3 / 4 | `MODEL` |
| [🔗 LTX Reference Enable](#node-18) | `LTXReferenceEnable` | 1 / 2 | `MODEL` |
| [🚫 LTX Reference Bypass](#node-19) | `LTXReferenceBypass` | 1 / 0 | `MODEL` |
| [🔍 LTX Latent Upsampler (Tiled)](#node-20) | `LTXVLatentUpsamplerTiled` | 3 / 5 | `LATENT` |

<a name="node-11"></a>

### 🔍 LTX Face Detector

工作流标识 `LTXFaceDetector`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Face Detector"]
    A["image · IMAGE"] -->|必填| N
    B["padding · FLOAT<br/>fallback_bbox · STRING<br/>debug · BOOLEAN"] -->|可选| N
    N -->|输出| Z["face_bbox · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `padding` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `fallback_bbox` | `STRING` | 文本 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `face_bbox` | `STRING` | 文本 |

<a name="node-12"></a>

### 🔍 LTX Model Inspector

工作流标识 `LTXModelInspector`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Model Inspector"]
    A["model · MODEL"] -->|必填| N
    B["name_filter · STRING<br/>focus_path · STRING<br/>max_modules_listed · INT<br/>trace_path_contains · STRING<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `name_filter` | `STRING` | 文本 |
| 可选 | `focus_path` | `STRING` | 文本 |
| 可选 | `max_modules_listed` | `INT` | 1 ～ 4000 |
| 可选 | `trace_path_contains` | `STRING` | 文本 |
| 可选 | `max_modules_traced` | `INT` | 0 ～ 200 |
| 可选 | `trace_calls_per_module` | `INT` | 1 ～ 10 |
| 可选 | `print_top_level` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-13"></a>

### 🧑 LTX Face Identity Reinforcer

工作流标识 `LTXFaceIdentityReinforcer`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Face Identity Reinforcer"]
    A["model · MODEL<br/>vae · VAE<br/>reference_image · IMAGE<br/>target_latent · LATENT"] -->|必填| N
    B["identity_strength · FLOAT<br/>face_padding · FLOAT<br/>auto_face_crop · BOOLEAN<br/>crop_zoom_factor · FLOAT<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `reference_image` | `IMAGE` | 图像批次 |
| 必填 | `target_latent` | `LATENT` | 潜空间样本 |
| 可选 | `identity_strength` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `face_padding` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `auto_face_crop` | `BOOLEAN` | 布尔值 |
| 可选 | `crop_zoom_factor` | `FLOAT` | 1.2 ～ 4.0 |
| 可选 | `spatial_gating` | `COMBO` | 下拉选项 |
| 可选 | `placement_mode` | `COMBO` | 下拉选项 |
| 可选 | `source_id` | `FLOAT` | 0.0 ～ 8.0 |
| 可选 | `phase_scale` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `reference_image_2` | `IMAGE` | 图像批次 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-14"></a>

### 🧠 LTX Likeness Semantic Clamp

工作流标识 `LTXLikenessSemanticClamp`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Likeness Semantic Clamp"]
    A["model · MODEL<br/>clip · CLIP<br/>positive · CONDITIONING<br/>suppression_strength · FLOAT"] -->|必填| N
    B["reference_info · REFERENCE_INFO<br/>face_modifier_text · STRING<br/>similarity_threshold · FLOAT<br/>auto_threshold · COMBO<br/>另有 7 项"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `suppression_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `reference_info` | `REFERENCE_INFO` | — |
| 可选 | `face_modifier_text` | `STRING` | 文本 |
| 可选 | `similarity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `auto_threshold` | `COMBO` | 下拉选项 |
| 可选 | `similarity_sharpness` | `FLOAT` | 1.0 ～ 64.0 |
| 可选 | `suppression_floor` | `FLOAT` | 0.0 ～ 0.9 |
| 可选 | `top_k` | `INT` | 1 ～ 16 |
| 可选 | `soft_edge_frac` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `override_face_bbox` | `STRING` | 文本 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-15"></a>

### 🧬 LTX Likeness Guide

工作流标识 `LTXLikenessGuide`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Likeness Guide"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>latent · LATENT<br/>另有 1 项"] -->|必填| N
    B["strength · FLOAT<br/>placement_mode · COMBO<br/>face_detect · COMBO<br/>reference_mask_mode · COMBO<br/>另有 9 项"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT<br/>reference_info · REFERENCE_INFO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `placement_mode` | `COMBO` | 下拉选项 |
| 可选 | `face_detect` | `COMBO` | 下拉选项 |
| 可选 | `reference_mask_mode` | `COMBO` | 下拉选项 |
| 可选 | `face_padding` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `crf` | `INT` | 0 ～ 51 |
| 可选 | `blur_radius` | `INT` | 0 ～ 7 |
| 可选 | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 可选 | `crop` | `COMBO` | 下拉选项 |
| 可选 | `attention_strength` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `face_bbox_within_reference` | `STRING` | 文本 |
| 可选 | `emit_latent` | `COMBO` | 下拉选项 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |
| 输出 4 | `reference_info` | `REFERENCE_INFO` | — |

<a name="node-16"></a>

### 🎬 LTX Reference Sequence

工作流标识 `LTXReferenceSequenceConditioning`　·　菜单 `10S Nodes/LTX2`

```mermaid
flowchart LR
    N["LTX Reference Sequence"]
    A["model · MODEL<br/>vae · VAE<br/>images · IMAGE"] -->|必填| N
    B["target_latent · LATENT<br/>start_frame · INT<br/>num_frames · INT<br/>strength · FLOAT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `target_latent` | `LATENT` | 潜空间样本 |
| 可选 | `start_frame` | `INT` | 0 ～ 240 |
| 可选 | `num_frames` | `INT` | 1 ～ 25 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `position_mode` | `COMBO` | 下拉选项 |
| 可选 | `verbose` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-17"></a>

### 🎴 LTX Reference Conditioning

工作流标识 `LTXReferenceConditioning`　·　菜单 `10S Nodes/LTX2`

```mermaid
flowchart LR
    N["LTX Reference Conditioning"]
    A["model · MODEL<br/>vae · VAE<br/>image · IMAGE"] -->|必填| N
    B["target_latent · LATENT<br/>strength · FLOAT<br/>position_mode · COMBO<br/>verbose · BOOLEAN"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `target_latent` | `LATENT` | 潜空间样本 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `position_mode` | `COMBO` | 下拉选项 |
| 可选 | `verbose` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-18"></a>

### 🔗 LTX Reference Enable

工作流标识 `LTXReferenceEnable`　·　菜单 `10S Nodes/LTX2`

```mermaid
flowchart LR
    N["LTX Reference Enable"]
    A["model · MODEL"] -->|必填| N
    B["zero_ref_timesteps · BOOLEAN<br/>verbose · BOOLEAN"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `zero_ref_timesteps` | `BOOLEAN` | 布尔值 |
| 可选 | `verbose` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-19"></a>

### 🚫 LTX Reference Bypass

工作流标识 `LTXReferenceBypass`　·　菜单 `10S Nodes/LTX2`

```mermaid
flowchart LR
    N["LTX Reference Bypass"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-20"></a>

### 🔍 LTX Latent Upsampler (Tiled)

工作流标识 `LTXVLatentUpsamplerTiled`　·　菜单 `10S Nodes/Latent`

```mermaid
flowchart LR
    N["LTX Latent Upsampler (Tiled)"]
    A["samples · LATENT<br/>upscale_model · LATENT_UPSCALE_MODEL<br/>vae · VAE"] -->|必填| N
    B["tile_size · INT<br/>overlap · INT<br/>max_size_for_no_tile · INT<br/>rotate_for_landscape · BOOLEAN<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `upscale_model` | `LATENT_UPSCALE_MODEL` | — |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `tile_size` | `INT` | 8 ～ 128 |
| 可选 | `overlap` | `INT` | 2 ～ 32 |
| 可选 | `max_size_for_no_tile` | `INT` | 8 ～ 256 |
| 可选 | `rotate_for_landscape` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

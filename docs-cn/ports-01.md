# 10S-Comfy-nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [💾 LTX Calibrator Flush](#node-1) | `LTXCalibratorFlush` | 2 / 1 | `LATENT` · `STRING` |
| [📊 LTX Activation Calibrator](#node-2) | `LTXActivationCalibrator` | 3 / 4 | `MODEL` · `STRING` |
| [💨 LTX Action Amplifier](#node-3) | `LTXActionAmplifier` | 4 / 9 | `MODEL` |
| [🔎 LTX Reference Probe](#node-4) | `LTXReferenceProbe` | 1 / 0 | `MODEL` · `STRING` |
| [🔬 Model Forward Probe](#node-5) | `ModelForwardProbe` | 1 / 3 | `MODEL` · `STRING` |
| [✂ LTX Likeness Crop](#node-6) | `LTXLikenessCrop` | 1 / 2 | `LATENT` |
| [🎭 LTX Likeness Anchor](#node-7) | `LTXLikenessAnchor` | 2 / 15 | `MODEL` |
| [🎯 LTX Latent Anchor](#node-8) | `LTXLatentAnchor` | 1 / 14 | `MODEL` |
| [🎯 LTX Latent Anchor Aware](#node-9) | `LTXLatentAnchorAware` | 1 / 18 | `MODEL` |
| [🔊 LTX Text Attention Amplifier](#node-10) | `LTXTextAttentionAmplifier` | 1 / 5 | `MODEL` |

<a name="node-1"></a>

### 💾 LTX Calibrator Flush

工作流标识 `LTXCalibratorFlush`　·　菜单 `10S Nodes/Calibration`

```mermaid
flowchart LR
    N["LTX Calibrator Flush"]
    A["latent · LATENT<br/>output_path · STRING"] -->|必填| N
    B["clear_after_flush · BOOLEAN"] -->|可选| N
    N -->|输出| Z["latent · LATENT<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `output_path` | `STRING` | 文本 |
| 可选 | `clear_after_flush` | `BOOLEAN` | 布尔值 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-2"></a>

### 📊 LTX Activation Calibrator

工作流标识 `LTXActivationCalibrator`　·　菜单 `10S Nodes/Calibration`

```mermaid
flowchart LR
    N["LTX Activation Calibrator"]
    A["model · MODEL<br/>output_path · STRING<br/>condition_label · STRING"] -->|必填| N
    B["target_filter · STRING<br/>exclude_filter · STRING<br/>reset · BOOLEAN<br/>max_targets · INT"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `output_path` | `STRING` | 文本 |
| 必填 | `condition_label` | `STRING` | 文本 |
| 可选 | `target_filter` | `STRING` | 文本 |
| 可选 | `exclude_filter` | `STRING` | 文本 |
| 可选 | `reset` | `BOOLEAN` | 布尔值 |
| 可选 | `max_targets` | `INT` | 1 ～ 20000 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-3"></a>

### 💨 LTX Action Amplifier

工作流标识 `LTXActionAmplifier`　·　菜单 `10S Nodes/Conditioning`

```mermaid
flowchart LR
    N["LTX Action Amplifier"]
    A["model · MODEL<br/>clip · CLIP<br/>positive · CONDITIONING<br/>amplification_strength · FLOAT"] -->|必填| N
    B["action_vocabulary_text · STRING<br/>scale_ceiling · FLOAT<br/>auto_threshold · COMBO<br/>similarity_threshold · FLOAT<br/>另有 5 项"] -->|可选| N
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
| 必填 | `amplification_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `action_vocabulary_text` | `STRING` | 文本 |
| 可选 | `scale_ceiling` | `FLOAT` | 0.05 ～ 1.0 |
| 可选 | `auto_threshold` | `COMBO` | 下拉选项 |
| 可选 | `similarity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `similarity_sharpness` | `FLOAT` | 1.0 ～ 64.0 |
| 可选 | `amplification_floor` | `FLOAT` | 0.0 ～ 0.9 |
| 可选 | `top_k` | `INT` | 1 ～ 16 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### 🔎 LTX Reference Probe

工作流标识 `LTXReferenceProbe`　·　菜单 `10S Nodes/Debug`

```mermaid
flowchart LR
    N["LTX Reference Probe"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-5"></a>

### 🔬 Model Forward Probe

工作流标识 `ModelForwardProbe`　·　菜单 `10S Nodes/Debug`

```mermaid
flowchart LR
    N["Model Forward Probe"]
    A["model · MODEL"] -->|必填| N
    B["kwargs_to_check · STRING<br/>substring_search · STRING<br/>max_depth · INT"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `kwargs_to_check` | `STRING` | 文本 |
| 可选 | `substring_search` | `STRING` | 文本 |
| 可选 | `max_depth` | `INT` | 1 ～ 12 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-6"></a>

### ✂ LTX Likeness Crop

工作流标识 `LTXLikenessCrop`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Likeness Crop"]
    A["latent · LATENT"] -->|必填| N
    B["reference_info · REFERENCE_INFO<br/>debug · BOOLEAN"] -->|可选| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 可选 | `reference_info` | `REFERENCE_INFO` | — |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-7"></a>

### 🎭 LTX Likeness Anchor

工作流标识 `LTXLikenessAnchor`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Likeness Anchor"]
    A["model · MODEL<br/>strength · FLOAT"] -->|必填| N
    B["reference_info · REFERENCE_INFO<br/>reference_source · COMBO<br/>frame_0_bbox · STRING<br/>similarity_threshold · FLOAT<br/>另有 11 项"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 0.8 |
| 可选 | `reference_info` | `REFERENCE_INFO` | — |
| 可选 | `reference_source` | `COMBO` | 下拉选项 |
| 可选 | `frame_0_bbox` | `STRING` | 文本 |
| 可选 | `similarity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `decay_with_distance` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 可选 | `advanced_mode` | `BOOLEAN` | 布尔值 |
| 可选 | `depth_curve` | `COMBO` | 下拉选项 |
| 可选 | `block_index_filter` | `STRING` | 文本 |
| 可选 | `similarity_sharpness` | `FLOAT` | 1.0 ～ 32.0 |
| 可选 | `override_face_bbox` | `STRING` | 文本 |
| 可选 | `skip_when_sigma_above` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `pull_mode` | `COMBO` | 下拉选项 |
| 可选 | `late_block_falloff` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-8"></a>

### 🎯 LTX Latent Anchor

工作流标识 `LTXLatentAnchor`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Latent Anchor"]
    A["model · MODEL"] -->|必填| N
    B["sigmas · SIGMAS<br/>strength · FLOAT<br/>cache_at_step · INT<br/>similarity_threshold · FLOAT<br/>另有 10 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 5.0 |
| 可选 | `cache_at_step` | `INT` | 0 ～ 100 |
| 可选 | `similarity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `decay_with_distance` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `advanced_mode` | `BOOLEAN` | 布尔值 |
| 可选 | `cache_mode` | `COMBO` | 下拉选项 |
| 可选 | `forwards_per_step` | `INT` | 1 ～ 8 |
| 可选 | `cache_warmup` | `INT` | 0 ～ 5000 |
| 可选 | `anchor_frame` | `INT` | 0 ～ 256 |
| 可选 | `depth_curve` | `COMBO` | 下拉选项 |
| 可选 | `block_index_filter` | `STRING` | 文本 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-9"></a>

### 🎯 LTX Latent Anchor Aware

工作流标识 `LTXLatentAnchorAware`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Latent Anchor Aware"]
    A["model · MODEL"] -->|必填| N
    B["reference_image · IMAGE<br/>vae · VAE<br/>energy_latent · LATENT<br/>sigmas · SIGMAS<br/>另有 14 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `reference_image` | `IMAGE` | 图像批次 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `energy_latent` | `LATENT` | 潜空间样本 |
| 可选 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 可选 | `strength` | `FLOAT` | 0.0 ～ 5.0 |
| 可选 | `cache_at_step` | `INT` | 0 ～ 100 |
| 可选 | `similarity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `decay_with_distance` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `energy_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 可选 | `advanced_mode` | `BOOLEAN` | 布尔值 |
| 可选 | `cache_mode` | `COMBO` | 下拉选项 |
| 可选 | `forwards_per_step` | `INT` | 1 ～ 8 |
| 可选 | `cache_warmup` | `INT` | 0 ～ 5000 |
| 可选 | `anchor_frame` | `INT` | 0 ～ 256 |
| 可选 | `depth_curve` | `COMBO` | 下拉选项 |
| 可选 | `block_index_filter` | `STRING` | 文本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-10"></a>

### 🔊 LTX Text Attention Amplifier

工作流标识 `LTXTextAttentionAmplifier`　·　菜单 `10S Nodes/Identity`

```mermaid
flowchart LR
    N["LTX Text Attention Amplifier"]
    A["model · MODEL"] -->|必填| N
    B["text_amplification · FLOAT<br/>spatial_focus · FLOAT<br/>block_index_filter · STRING<br/>bypass · BOOLEAN<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 可选 | `text_amplification` | `FLOAT` | 1.0 ～ 3.0 |
| 可选 | `spatial_focus` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `block_index_filter` | `STRING` | 文本 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

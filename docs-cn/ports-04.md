# 10S-Comfy-nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🎯 STG Guider](#node-31) | `LTX2STGGuider` | 7 / 12 | `GUIDER` |
| [🎲 LTX Tiled Sampler](#node-32) | `LTXTiledSampler` | 5 / 8 | `LATENT` |

<a name="node-31"></a>

### 🎯 STG Guider

工作流标识 `LTX2STGGuider`　·　菜单 `10S Nodes/Sampling`

```mermaid
flowchart LR
    N["STG Guider"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>sigmas · SIGMAS<br/>另有 3 项"] -->|必填| N
    B["cfg_mode · COMBO<br/>cfg_min · FLOAT<br/>cfg_max · FLOAT<br/>stg_mode · COMBO<br/>另有 8 项"] -->|可选| N
    N -->|输出| Z["GUIDER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `cfg_per_step` | `STRING` | 文本 |
| 必填 | `stg_scale_per_step` | `STRING` | 文本 |
| 必填 | `stg_rescale_per_step` | `STRING` | 文本 |
| 可选 | `cfg_mode` | `COMBO` | 下拉选项 |
| 可选 | `cfg_min` | `FLOAT` | 0.0 ～ 30.0 |
| 可选 | `cfg_max` | `FLOAT` | 0.0 ～ 30.0 |
| 可选 | `stg_mode` | `COMBO` | 下拉选项 |
| 可选 | `stg_min` | `FLOAT` | 0.0 ～ 30.0 |
| 可选 | `stg_max` | `FLOAT` | 0.0 ～ 30.0 |
| 可选 | `stg_rescale_mode` | `COMBO` | 下拉选项 |
| 可选 | `stg_rescale_min` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `stg_rescale_max` | `FLOAT` | 0.0 ～ 2.0 |
| 可选 | `block_indices` | `STRING` | 文本 |
| 可选 | `skip_steps_sigma_threshold` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-32"></a>

### 🎲 LTX Tiled Sampler

工作流标识 `LTXTiledSampler`　·　菜单 `10S Nodes/Sampling`

```mermaid
flowchart LR
    N["LTX Tiled Sampler"]
    A["noise · NOISE<br/>guider · GUIDER<br/>sampler · SAMPLER<br/>sigmas · SIGMAS<br/>另有 1 项"] -->|必填| N
    B["bypass_tiling · BOOLEAN<br/>tile_axis · COMBO<br/>n_tiles · INT<br/>tile_overlap · INT<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["output · LATENT<br/>denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise` | `NOISE` | — |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 可选 | `bypass_tiling` | `BOOLEAN` | 布尔值 |
| 可选 | `tile_axis` | `COMBO` | 下拉选项 |
| 可选 | `n_tiles` | `INT` | 1 ～ 8 |
| 可选 | `tile_overlap` | `INT` | 0 ～ 32 |
| 可选 | `max_size_for_no_tile` | `INT` | 8 ～ 256 |
| 可选 | `audio_pass` | `COMBO` | 下拉选项 |
| 可选 | `audio_carrier_tile` | `COMBO` | 下拉选项 |
| 可选 | `debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |
| 输出 2 | `denoised_output` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

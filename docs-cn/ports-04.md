# 10S Comfy Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🎯 STG Guider](#node-31) | `LTX2STGGuider` | 7 / 12 | `GUIDER` |
| [🎲 LTX Tiled Sampler](#node-32) | `LTXTiledSampler` | 5 / 8 | `LATENT` |

<a name="node-31"></a>

### 🎯 STG Guider

工作流标识 `LTX2STGGuider`　·　菜单 `10S Nodes/Sampling`

![🎯 STG Guider · 接线图](art/node-031.svg)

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

![🎲 LTX Tiled Sampler · 接线图](art/node-032.svg)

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

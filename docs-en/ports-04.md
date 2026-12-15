# 10S Comfy Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎯 STG Guider](#node-31) | `LTX2STGGuider` | 7 / 12 | `GUIDER` |
| [🎲 LTX Tiled Sampler](#node-32) | `LTXTiledSampler` | 5 / 8 | `LATENT` |

<a name="node-31"></a>

### 🎯 STG Guider

Workflow ID `LTX2STGGuider` · Menu `10S Nodes/Sampling`

![🎯 STG Guider · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `cfg_per_step` | `STRING` | Text |
| Required | `stg_scale_per_step` | `STRING` | Text |
| Required | `stg_rescale_per_step` | `STRING` | Text |
| Optional | `cfg_mode` | `COMBO` | Dropdown |
| Optional | `cfg_min` | `FLOAT` | 0.0 to 30.0 |
| Optional | `cfg_max` | `FLOAT` | 0.0 to 30.0 |
| Optional | `stg_mode` | `COMBO` | Dropdown |
| Optional | `stg_min` | `FLOAT` | 0.0 to 30.0 |
| Optional | `stg_max` | `FLOAT` | 0.0 to 30.0 |
| Optional | `stg_rescale_mode` | `COMBO` | Dropdown |
| Optional | `stg_rescale_min` | `FLOAT` | 0.0 to 2.0 |
| Optional | `stg_rescale_max` | `FLOAT` | 0.0 to 2.0 |
| Optional | `block_indices` | `STRING` | Text |
| Optional | `skip_steps_sigma_threshold` | `FLOAT` | 0.0 to 100.0 |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-32"></a>

### 🎲 LTX Tiled Sampler

Workflow ID `LTXTiledSampler` · Menu `10S Nodes/Sampling`

![🎲 LTX Tiled Sampler · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise` | `NOISE` | — |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `latent_image` | `LATENT` | Latent samples |
| Optional | `bypass_tiling` | `BOOLEAN` | Boolean |
| Optional | `tile_axis` | `COMBO` | Dropdown |
| Optional | `n_tiles` | `INT` | 1 to 8 |
| Optional | `tile_overlap` | `INT` | 0 to 32 |
| Optional | `max_size_for_no_tile` | `INT` | 8 to 256 |
| Optional | `audio_pass` | `COMBO` | Dropdown |
| Optional | `audio_carrier_tile` | `COMBO` | Dropdown |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `output` | `LATENT` | Latent samples |
| Output 2 | `denoised_output` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-03.md)

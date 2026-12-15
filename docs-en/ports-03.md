# 10S Comfy Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `LatentMotionRetime` · Menu `10S Nodes/Latents`

![⏱️ Latent Motion Retime · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Optional | `source_fps` | `FLOAT` | 1.0 to 120.0 |
| Optional | `target_fps` | `FLOAT` | 1.0 to 120.0 |
| Optional | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `manual_scale` | `FLOAT` | 0.0 to 2.0 |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-22"></a>

### ⚡ Latent Motion Sharpener

Workflow ID `LatentMotionSharpener` · Menu `10S Nodes/Latents`

![⚡ Latent Motion Sharpener · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Optional | `base_sharpen` | `FLOAT` | 0.0 to 1.0 |
| Optional | `motion_sharpen` | `FLOAT` | 0.0 to 2.0 |
| Optional | `motion_thresh` | `FLOAT` | 0.0 to 0.5 |
| Optional | `temporal_smooth_mask` | `BOOLEAN` | Boolean |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-23"></a>

### 🎞️ Latent Temporal Upsampler

Workflow ID `LatentTemporalUpsampler` · Menu `10S Nodes/Latents`

![🎞️ Latent Temporal Upsampler · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `source_fps` | `FLOAT` | 1.0 to 120.0 |
| Required | `target_fps` | `FLOAT` | 1.0 to 120.0 |
| Optional | `interp_mode` | `COMBO` | Dropdown |
| Optional | `auto_retime` | `BOOLEAN` | Boolean |
| Optional | `motion_scale` | `FLOAT` | 0.0 to 3.0 |
| Optional | `spatial_sharpen` | `FLOAT` | 0.0 to 1.0 |
| Optional | `ltx_safe` | `BOOLEAN` | Boolean |
| Optional | `override_frames` | `INT` | 0 to 4096 |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-24"></a>

### 🎵 Audio Latent Stretch

Workflow ID `AudioLatentStretch` · Menu `10S Nodes/Latents`

![🎵 Audio Latent Stretch · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio_latent` | `LATENT` | Latent samples |
| Required | `source_fps` | `FLOAT` | 1.0 to 120.0 |
| Required | `target_fps` | `FLOAT` | 1.0 to 120.0 |
| Optional | `interp_mode` | `COMBO` | Dropdown |
| Output 1 | `audio_latent` | `LATENT` | Latent samples |

<a name="node-25"></a>

### 👻 Latent Temporal Inpainter

Workflow ID `LatentTemporalInpainter` · Menu `10S Nodes/Latents`

![👻 Latent Temporal Inpainter · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Optional | `anchor_sigma` | `FLOAT` | 0.0 to 0.3 |
| Optional | `ghost_sigma` | `FLOAT` | 0.05 to 0.8 |
| Optional | `score_gamma` | `FLOAT` | 0.01 to 5.0 |
| Optional | `anchor_blend` | `FLOAT` | 0.0 to 1.0 |
| Optional | `seed` | `INT` | Integer |
| Optional | `debug_scores` | `BOOLEAN` | Boolean |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-26"></a>

### 🔀 Latent Cross Fade Auto Concat

Workflow ID `LatentCrossFadeAutoConcat` · Menu `10S Nodes/Latents`

![🔀 Latent Cross Fade Auto Concat · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `frames_0` | `LATENT` | Latent samples |
| Required | `frames_1` | `LATENT` | Latent samples |
| Optional | `match_spatial` | `BOOLEAN` | Boolean |
| Optional | `interpolate_mode` | `COMBO` | Dropdown |
| Optional | `cross_fade_frames` | `INT` | 0 to 24 |
| Optional | `fade_curve` | `COMBO` | Dropdown |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-27"></a>

### 🎚️ LTX LoRA Stack (AV)

Workflow ID `LTXLoraStackAV` · Menu `10S Nodes/LoRA`

![🎚️ LTX LoRA Stack (AV) · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `num_loras` | `INT` | 1 to 12 |
| Optional | `lora_1` | `COMBO` | Dropdown |
| Optional | `strength_1` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_2` | `COMBO` | Dropdown |
| Optional | `strength_2` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_3` | `COMBO` | Dropdown |
| Optional | `strength_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_4` | `COMBO` | Dropdown |
| Optional | `strength_4` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_4` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_4` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_5` | `COMBO` | Dropdown |
| Optional | `strength_5` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_5` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_5` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_6` | `COMBO` | Dropdown |
| Optional | `strength_6` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_6` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_6` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_7` | `COMBO` | Dropdown |
| Optional | `strength_7` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_7` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_7` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_8` | `COMBO` | Dropdown |
| Optional | `strength_8` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_8` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_8` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_9` | `COMBO` | Dropdown |
| Optional | `strength_9` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_9` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_9` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_10` | `COMBO` | Dropdown |
| Optional | `strength_10` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_10` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_10` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_11` | `COMBO` | Dropdown |
| Optional | `strength_11` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_11` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_11` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_12` | `COMBO` | Dropdown |
| Optional | `strength_12` | `FLOAT` | -10.0 to 10.0 |
| Optional | `audio_weight_12` | `FLOAT` | -10.0 to 10.0 |
| Optional | `video_weight_12` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-28"></a>

### 🌀 Echo DMD Sampler

Workflow ID `EchoDMDSampler` · Menu `10S Nodes/Sampling`

![🌀 Echo DMD Sampler · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `sampler` | `SAMPLER` | Sampler |

<a name="node-29"></a>

### 🌀 Echo DMD Sigma Remap

Workflow ID `EchoDMDSigmaRemap` · Menu `10S Nodes/Sampling`

![🌀 Echo DMD Sigma Remap · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `method` | `COMBO` | `interpolate` / `nearest` / `none` |
| Output 1 | `sigmas` | `SIGMAS` | Sigma schedule |

<a name="node-30"></a>

### 🌀 Echo DMD Sigmas

Workflow ID `EchoDMDSigmas` · Menu `10S Nodes/Sampling`

![🌀 Echo DMD Sigmas · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `preset` | `COMBO` | Dropdown |
| Required | `custom_sigmas` | `STRING` | Text |
| Output 1 | `sigmas` | `SIGMAS` | Sigma schedule |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

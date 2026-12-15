# 10S Comfy Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `LTXCalibratorFlush` · Menu `10S Nodes/Calibration`

![💾 LTX Calibrator Flush · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `output_path` | `STRING` | Text |
| Optional | `clear_after_flush` | `BOOLEAN` | Boolean |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `report` | `STRING` | Text |

<a name="node-2"></a>

### 📊 LTX Activation Calibrator

Workflow ID `LTXActivationCalibrator` · Menu `10S Nodes/Calibration`

![📊 LTX Activation Calibrator · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `output_path` | `STRING` | Text |
| Required | `condition_label` | `STRING` | Text |
| Optional | `target_filter` | `STRING` | Text |
| Optional | `exclude_filter` | `STRING` | Text |
| Optional | `reset` | `BOOLEAN` | Boolean |
| Optional | `max_targets` | `INT` | 1 to 20000 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `report` | `STRING` | Text |

<a name="node-3"></a>

### 💨 LTX Action Amplifier

Workflow ID `LTXActionAmplifier` · Menu `10S Nodes/Conditioning`

![💨 LTX Action Amplifier · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `amplification_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `action_vocabulary_text` | `STRING` | Text |
| Optional | `scale_ceiling` | `FLOAT` | 0.05 to 1.0 |
| Optional | `auto_threshold` | `COMBO` | Dropdown |
| Optional | `similarity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `similarity_sharpness` | `FLOAT` | 1.0 to 64.0 |
| Optional | `amplification_floor` | `FLOAT` | 0.0 to 0.9 |
| Optional | `top_k` | `INT` | 1 to 16 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-4"></a>

### 🔎 LTX Reference Probe

Workflow ID `LTXReferenceProbe` · Menu `10S Nodes/Debug`

![🔎 LTX Reference Probe · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `report` | `STRING` | Text |

<a name="node-5"></a>

### 🔬 Model Forward Probe

Workflow ID `ModelForwardProbe` · Menu `10S Nodes/Debug`

![🔬 Model Forward Probe · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `kwargs_to_check` | `STRING` | Text |
| Optional | `substring_search` | `STRING` | Text |
| Optional | `max_depth` | `INT` | 1 to 12 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `report` | `STRING` | Text |

<a name="node-6"></a>

### ✂ LTX Likeness Crop

Workflow ID `LTXLikenessCrop` · Menu `10S Nodes/Identity`

![✂ LTX Likeness Crop · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Optional | `reference_info` | `REFERENCE_INFO` | — |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-7"></a>

### 🎭 LTX Likeness Anchor

Workflow ID `LTXLikenessAnchor` · Menu `10S Nodes/Identity`

![🎭 LTX Likeness Anchor · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `strength` | `FLOAT` | 0.0 to 0.8 |
| Optional | `reference_info` | `REFERENCE_INFO` | — |
| Optional | `reference_source` | `COMBO` | Dropdown |
| Optional | `frame_0_bbox` | `STRING` | Text |
| Optional | `similarity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `decay_with_distance` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Optional | `advanced_mode` | `BOOLEAN` | Boolean |
| Optional | `depth_curve` | `COMBO` | Dropdown |
| Optional | `block_index_filter` | `STRING` | Text |
| Optional | `similarity_sharpness` | `FLOAT` | 1.0 to 32.0 |
| Optional | `override_face_bbox` | `STRING` | Text |
| Optional | `skip_when_sigma_above` | `FLOAT` | 0.0 to 1.0 |
| Optional | `pull_mode` | `COMBO` | Dropdown |
| Optional | `late_block_falloff` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-8"></a>

### 🎯 LTX Latent Anchor

Workflow ID `LTXLatentAnchor` · Menu `10S Nodes/Identity`

![🎯 LTX Latent Anchor · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `sigmas` | `SIGMAS` | Sigma schedule |
| Optional | `strength` | `FLOAT` | 0.0 to 5.0 |
| Optional | `cache_at_step` | `INT` | 0 to 100 |
| Optional | `similarity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `decay_with_distance` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `advanced_mode` | `BOOLEAN` | Boolean |
| Optional | `cache_mode` | `COMBO` | Dropdown |
| Optional | `forwards_per_step` | `INT` | 1 to 8 |
| Optional | `cache_warmup` | `INT` | 0 to 5000 |
| Optional | `anchor_frame` | `INT` | 0 to 256 |
| Optional | `depth_curve` | `COMBO` | Dropdown |
| Optional | `block_index_filter` | `STRING` | Text |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-9"></a>

### 🎯 LTX Latent Anchor Aware

Workflow ID `LTXLatentAnchorAware` · Menu `10S Nodes/Identity`

![🎯 LTX Latent Anchor Aware · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `reference_image` | `IMAGE` | Image batch |
| Optional | `vae` | `VAE` | VAE |
| Optional | `energy_latent` | `LATENT` | Latent samples |
| Optional | `sigmas` | `SIGMAS` | Sigma schedule |
| Optional | `strength` | `FLOAT` | 0.0 to 5.0 |
| Optional | `cache_at_step` | `INT` | 0 to 100 |
| Optional | `similarity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `decay_with_distance` | `FLOAT` | 0.0 to 1.0 |
| Optional | `energy_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Optional | `advanced_mode` | `BOOLEAN` | Boolean |
| Optional | `cache_mode` | `COMBO` | Dropdown |
| Optional | `forwards_per_step` | `INT` | 1 to 8 |
| Optional | `cache_warmup` | `INT` | 0 to 5000 |
| Optional | `anchor_frame` | `INT` | 0 to 256 |
| Optional | `depth_curve` | `COMBO` | Dropdown |
| Optional | `block_index_filter` | `STRING` | Text |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-10"></a>

### 🔊 LTX Text Attention Amplifier

Workflow ID `LTXTextAttentionAmplifier` · Menu `10S Nodes/Identity`

![🔊 LTX Text Attention Amplifier · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `text_amplification` | `FLOAT` | 1.0 to 3.0 |
| Optional | `spatial_focus` | `FLOAT` | 0.0 to 1.0 |
| Optional | `block_index_filter` | `STRING` | Text |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

[Node index](nodes.md) · [Next](ports-02.md)

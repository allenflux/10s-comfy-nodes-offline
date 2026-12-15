# 10S Comfy Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `LTXFaceDetector` · Menu `10S Nodes/Identity`

![🔍 LTX Face Detector · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Optional | `padding` | `FLOAT` | 0.0 to 0.5 |
| Optional | `fallback_bbox` | `STRING` | Text |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `face_bbox` | `STRING` | Text |

<a name="node-12"></a>

### 🔍 LTX Model Inspector

Workflow ID `LTXModelInspector` · Menu `10S Nodes/Identity`

![🔍 LTX Model Inspector · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `name_filter` | `STRING` | Text |
| Optional | `focus_path` | `STRING` | Text |
| Optional | `max_modules_listed` | `INT` | 1 to 4000 |
| Optional | `trace_path_contains` | `STRING` | Text |
| Optional | `max_modules_traced` | `INT` | 0 to 200 |
| Optional | `trace_calls_per_module` | `INT` | 1 to 10 |
| Optional | `print_top_level` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-13"></a>

### 🧑 LTX Face Identity Reinforcer

Workflow ID `LTXFaceIdentityReinforcer` · Menu `10S Nodes/Identity`

![🧑 LTX Face Identity Reinforcer · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `reference_image` | `IMAGE` | Image batch |
| Required | `target_latent` | `LATENT` | Latent samples |
| Optional | `identity_strength` | `FLOAT` | 0.0 to 2.0 |
| Optional | `face_padding` | `FLOAT` | 0.0 to 0.5 |
| Optional | `auto_face_crop` | `BOOLEAN` | Boolean |
| Optional | `crop_zoom_factor` | `FLOAT` | 1.2 to 4.0 |
| Optional | `spatial_gating` | `COMBO` | Dropdown |
| Optional | `placement_mode` | `COMBO` | Dropdown |
| Optional | `source_id` | `FLOAT` | 0.0 to 8.0 |
| Optional | `phase_scale` | `FLOAT` | 0.0 to 2.0 |
| Optional | `reference_image_2` | `IMAGE` | Image batch |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-14"></a>

### 🧠 LTX Likeness Semantic Clamp

Workflow ID `LTXLikenessSemanticClamp` · Menu `10S Nodes/Identity`

![🧠 LTX Likeness Semantic Clamp · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `suppression_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `reference_info` | `REFERENCE_INFO` | — |
| Optional | `face_modifier_text` | `STRING` | Text |
| Optional | `similarity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `auto_threshold` | `COMBO` | Dropdown |
| Optional | `similarity_sharpness` | `FLOAT` | 1.0 to 64.0 |
| Optional | `suppression_floor` | `FLOAT` | 0.0 to 0.9 |
| Optional | `top_k` | `INT` | 1 to 16 |
| Optional | `soft_edge_frac` | `FLOAT` | 0.0 to 0.5 |
| Optional | `override_face_bbox` | `STRING` | Text |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-15"></a>

### 🧬 LTX Likeness Guide

Workflow ID `LTXLikenessGuide` · Menu `10S Nodes/Identity`

![🧬 LTX Likeness Guide · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image` | `IMAGE` | Image batch |
| Optional | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `placement_mode` | `COMBO` | Dropdown |
| Optional | `face_detect` | `COMBO` | Dropdown |
| Optional | `reference_mask_mode` | `COMBO` | Dropdown |
| Optional | `face_padding` | `FLOAT` | 0.0 to 0.5 |
| Optional | `crf` | `INT` | 0 to 51 |
| Optional | `blur_radius` | `INT` | 0 to 7 |
| Optional | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Optional | `crop` | `COMBO` | Dropdown |
| Optional | `attention_strength` | `FLOAT` | 0.0 to 2.0 |
| Optional | `face_bbox_within_reference` | `STRING` | Text |
| Optional | `emit_latent` | `COMBO` | Dropdown |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |
| Output 4 | `reference_info` | `REFERENCE_INFO` | — |

<a name="node-16"></a>

### 🎬 LTX Reference Sequence

Workflow ID `LTXReferenceSequenceConditioning` · Menu `10S Nodes/LTX2`

![🎬 LTX Reference Sequence · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `images` | `IMAGE` | Image batch |
| Optional | `target_latent` | `LATENT` | Latent samples |
| Optional | `start_frame` | `INT` | 0 to 240 |
| Optional | `num_frames` | `INT` | 1 to 25 |
| Optional | `strength` | `FLOAT` | 0.0 to 2.0 |
| Optional | `position_mode` | `COMBO` | Dropdown |
| Optional | `verbose` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-17"></a>

### 🎴 LTX Reference Conditioning

Workflow ID `LTXReferenceConditioning` · Menu `10S Nodes/LTX2`

![🎴 LTX Reference Conditioning · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `image` | `IMAGE` | Image batch |
| Optional | `target_latent` | `LATENT` | Latent samples |
| Optional | `strength` | `FLOAT` | 0.0 to 2.0 |
| Optional | `position_mode` | `COMBO` | Dropdown |
| Optional | `verbose` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-18"></a>

### 🔗 LTX Reference Enable

Workflow ID `LTXReferenceEnable` · Menu `10S Nodes/LTX2`

![🔗 LTX Reference Enable · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Optional | `zero_ref_timesteps` | `BOOLEAN` | Boolean |
| Optional | `verbose` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-19"></a>

### 🚫 LTX Reference Bypass

Workflow ID `LTXReferenceBypass` · Menu `10S Nodes/LTX2`

![🚫 LTX Reference Bypass · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-20"></a>

### 🔍 LTX Latent Upsampler (Tiled)

Workflow ID `LTXVLatentUpsamplerTiled` · Menu `10S Nodes/Latent`

![🔍 LTX Latent Upsampler (Tiled) · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `upscale_model` | `LATENT_UPSCALE_MODEL` | — |
| Required | `vae` | `VAE` | VAE |
| Optional | `tile_size` | `INT` | 8 to 128 |
| Optional | `overlap` | `INT` | 2 to 32 |
| Optional | `max_size_for_no_tile` | `INT` | 8 to 256 |
| Optional | `rotate_for_landscape` | `BOOLEAN` | Boolean |
| Optional | `debug` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

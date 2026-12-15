# 10S Comfy Nodes · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [10S Nodes/Calibration](#group-1) (2)
- [10S Nodes/Conditioning](#group-2) (1)
- [10S Nodes/Debug](#group-3) (2)
- [10S Nodes/Identity](#group-4) (10)
- [10S Nodes/LTX2](#group-5) (4)
- [10S Nodes/Latent](#group-6) (1)
- [10S Nodes/Latents](#group-7) (6)
- [10S Nodes/LoRA](#group-8) (1)
- [10S Nodes/Sampling](#group-9) (5)

</details>

<a name="group-1"></a>

### 10S Nodes/Calibration

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [💾 LTX Calibrator Flush](ports-01.md#node-1) | `LTXCalibratorFlush` | 2 / 1 | `LATENT` · `STRING` |
| [📊 LTX Activation Calibrator](ports-01.md#node-2) | `LTXActivationCalibrator` | 3 / 4 | `MODEL` · `STRING` |

<a name="group-2"></a>

### 10S Nodes/Conditioning

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [💨 LTX Action Amplifier](ports-01.md#node-3) | `LTXActionAmplifier` | 4 / 9 | `MODEL` |

<a name="group-3"></a>

### 10S Nodes/Debug

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔎 LTX Reference Probe](ports-01.md#node-4) | `LTXReferenceProbe` | 1 / 0 | `MODEL` · `STRING` |
| [🔬 Model Forward Probe](ports-01.md#node-5) | `ModelForwardProbe` | 1 / 3 | `MODEL` · `STRING` |

<a name="group-4"></a>

### 10S Nodes/Identity

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [✂ LTX Likeness Crop](ports-01.md#node-6) | `LTXLikenessCrop` | 1 / 2 | `LATENT` |
| [🎭 LTX Likeness Anchor](ports-01.md#node-7) | `LTXLikenessAnchor` | 2 / 15 | `MODEL` |
| [🎯 LTX Latent Anchor](ports-01.md#node-8) | `LTXLatentAnchor` | 1 / 14 | `MODEL` |
| [🎯 LTX Latent Anchor Aware](ports-01.md#node-9) | `LTXLatentAnchorAware` | 1 / 18 | `MODEL` |
| [🔊 LTX Text Attention Amplifier](ports-01.md#node-10) | `LTXTextAttentionAmplifier` | 1 / 5 | `MODEL` |
| [🔍 LTX Face Detector](ports-02.md#node-11) | `LTXFaceDetector` | 1 / 3 | `STRING` |
| [🔍 LTX Model Inspector](ports-02.md#node-12) | `LTXModelInspector` | 1 / 7 | `MODEL` |
| [🧑 LTX Face Identity Reinforcer](ports-02.md#node-13) | `LTXFaceIdentityReinforcer` | 4 / 10 | `MODEL` |
| [🧠 LTX Likeness Semantic Clamp](ports-02.md#node-14) | `LTXLikenessSemanticClamp` | 4 / 11 | `MODEL` |
| [🧬 LTX Likeness Guide](ports-02.md#node-15) | `LTXLikenessGuide` | 5 / 13 | `CONDITIONING` · `LATENT` · `REFERENCE_INFO` |

<a name="group-5"></a>

### 10S Nodes/LTX2

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎬 LTX Reference Sequence](ports-02.md#node-16) | `LTXReferenceSequenceConditioning` | 3 / 6 | `MODEL` |
| [🎴 LTX Reference Conditioning](ports-02.md#node-17) | `LTXReferenceConditioning` | 3 / 4 | `MODEL` |
| [🔗 LTX Reference Enable](ports-02.md#node-18) | `LTXReferenceEnable` | 1 / 2 | `MODEL` |
| [🚫 LTX Reference Bypass](ports-02.md#node-19) | `LTXReferenceBypass` | 1 / 0 | `MODEL` |

<a name="group-6"></a>

### 10S Nodes/Latent

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🔍 LTX Latent Upsampler (Tiled)](ports-02.md#node-20) | `LTXVLatentUpsamplerTiled` | 3 / 5 | `LATENT` |

<a name="group-7"></a>

### 10S Nodes/Latents

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [⏱️ Latent Motion Retime](ports-03.md#node-21) | `LatentMotionRetime` | 1 / 4 | `LATENT` |
| [⚡ Latent Motion Sharpener](ports-03.md#node-22) | `LatentMotionSharpener` | 1 / 4 | `LATENT` |
| [🎞️ Latent Temporal Upsampler](ports-03.md#node-23) | `LatentTemporalUpsampler` | 3 / 6 | `LATENT` |
| [🎵 Audio Latent Stretch](ports-03.md#node-24) | `AudioLatentStretch` | 3 / 1 | `LATENT` |
| [👻 Latent Temporal Inpainter](ports-03.md#node-25) | `LatentTemporalInpainter` | 1 / 6 | `LATENT` |
| [🔀 Latent Cross Fade Auto Concat](ports-03.md#node-26) | `LatentCrossFadeAutoConcat` | 2 / 4 | `LATENT` |

<a name="group-8"></a>

### 10S Nodes/LoRA

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🎚️ LTX LoRA Stack (AV)](ports-03.md#node-27) | `LTXLoraStackAV` | 2 / 48 | `MODEL` |

<a name="group-9"></a>

### 10S Nodes/Sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🌀 Echo DMD Sampler](ports-03.md#node-28) | `EchoDMDSampler` | 0 / 0 | `SAMPLER` |
| [🌀 Echo DMD Sigma Remap](ports-03.md#node-29) | `EchoDMDSigmaRemap` | 2 / 0 | `SIGMAS` |
| [🌀 Echo DMD Sigmas](ports-03.md#node-30) | `EchoDMDSigmas` | 2 / 0 | `SIGMAS` |
| [🎯 STG Guider](ports-04.md#node-31) | `LTX2STGGuider` | 7 / 12 | `GUIDER` |
| [🎲 LTX Tiled Sampler](ports-04.md#node-32) | `LTXTiledSampler` | 5 / 8 | `LATENT` |

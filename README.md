<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="10S Comfy Nodes · 用参考人脸约束视频中的人物特征"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/136-echo-sigma-schedule.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 LTX 视频生成提供参考图引导、人脸特征约束和动作幅度控制。可以先裁出参考人脸，再调节身份引导与运动强度，观察人物在不同帧中的变化。

## 使用示例

![接入人物参考图 → 开启人脸检测 → 调整参考引导强度 → 采样后逐帧对照](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.10.0**　·　**32** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install 10s-comfy-nodes-offline@1.10.0 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **💾 LTX Calibrator Flush**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [💾 LTX Calibrator Flush](docs-cn/ports-01.md#node-1) | `LTXCalibratorFlush` | 2 / 1 | `LATENT` · `STRING` |
| [📊 LTX Activation Calibrator](docs-cn/ports-01.md#node-2) | `LTXActivationCalibrator` | 3 / 4 | `MODEL` · `STRING` |
| [💨 LTX Action Amplifier](docs-cn/ports-01.md#node-3) | `LTXActionAmplifier` | 4 / 9 | `MODEL` |
| [🔎 LTX Reference Probe](docs-cn/ports-01.md#node-4) | `LTXReferenceProbe` | 1 / 0 | `MODEL` · `STRING` |
| [🔬 Model Forward Probe](docs-cn/ports-01.md#node-5) | `ModelForwardProbe` | 1 / 3 | `MODEL` · `STRING` |
| [✂ LTX Likeness Crop](docs-cn/ports-01.md#node-6) | `LTXLikenessCrop` | 1 / 2 | `LATENT` |
| [🎭 LTX Likeness Anchor](docs-cn/ports-01.md#node-7) | `LTXLikenessAnchor` | 2 / 15 | `MODEL` |
| [🎯 LTX Latent Anchor](docs-cn/ports-01.md#node-8) | `LTXLatentAnchor` | 1 / 14 | `MODEL` |
| [🎯 LTX Latent Anchor Aware](docs-cn/ports-01.md#node-9) | `LTXLatentAnchorAware` | 1 / 18 | `MODEL` |
| [🔊 LTX Text Attention Amplifier](docs-cn/ports-01.md#node-10) | `LTXTextAttentionAmplifier` | 1 / 5 | `MODEL` |
| [🔍 LTX Face Detector](docs-cn/ports-02.md#node-11) | `LTXFaceDetector` | 1 / 3 | `STRING` |
| [🔍 LTX Model Inspector](docs-cn/ports-02.md#node-12) | `LTXModelInspector` | 1 / 7 | `MODEL` |
| [🧑 LTX Face Identity Reinforcer](docs-cn/ports-02.md#node-13) | `LTXFaceIdentityReinforcer` | 4 / 10 | `MODEL` |
| [🧠 LTX Likeness Semantic Clamp](docs-cn/ports-02.md#node-14) | `LTXLikenessSemanticClamp` | 4 / 11 | `MODEL` |
| [🧬 LTX Likeness Guide](docs-cn/ports-02.md#node-15) | `LTXLikenessGuide` | 5 / 13 | `CONDITIONING` · `LATENT` · `REFERENCE_INFO` |
| [🎬 LTX Reference Sequence](docs-cn/ports-02.md#node-16) | `LTXReferenceSequenceConditioning` | 3 / 6 | `MODEL` |
| [🎴 LTX Reference Conditioning](docs-cn/ports-02.md#node-17) | `LTXReferenceConditioning` | 3 / 4 | `MODEL` |
| [🔗 LTX Reference Enable](docs-cn/ports-02.md#node-18) | `LTXReferenceEnable` | 1 / 2 | `MODEL` |
| [🚫 LTX Reference Bypass](docs-cn/ports-02.md#node-19) | `LTXReferenceBypass` | 1 / 0 | `MODEL` |
| [🔍 LTX Latent Upsampler (Tiled)](docs-cn/ports-02.md#node-20) | `LTXVLatentUpsamplerTiled` | 3 / 5 | `LATENT` |
| [⏱️ Latent Motion Retime](docs-cn/ports-03.md#node-21) | `LatentMotionRetime` | 1 / 4 | `LATENT` |
| [⚡ Latent Motion Sharpener](docs-cn/ports-03.md#node-22) | `LatentMotionSharpener` | 1 / 4 | `LATENT` |
| [🎞️ Latent Temporal Upsampler](docs-cn/ports-03.md#node-23) | `LatentTemporalUpsampler` | 3 / 6 | `LATENT` |
| [🎵 Audio Latent Stretch](docs-cn/ports-03.md#node-24) | `AudioLatentStretch` | 3 / 1 | `LATENT` |
| [👻 Latent Temporal Inpainter](docs-cn/ports-03.md#node-25) | `LatentTemporalInpainter` | 1 / 6 | `LATENT` |
| [🔀 Latent Cross Fade Auto Concat](docs-cn/ports-03.md#node-26) | `LatentCrossFadeAutoConcat` | 2 / 4 | `LATENT` |
| [🎚️ LTX LoRA Stack (AV)](docs-cn/ports-03.md#node-27) | `LTXLoraStackAV` | 2 / 48 | `MODEL` |
| [🌀 Echo DMD Sampler](docs-cn/ports-03.md#node-28) | `EchoDMDSampler` | 0 / 0 | `SAMPLER` |
| [🌀 Echo DMD Sigma Remap](docs-cn/ports-03.md#node-29) | `EchoDMDSigmaRemap` | 2 / 0 | `SIGMAS` |
| [🌀 Echo DMD Sigmas](docs-cn/ports-03.md#node-30) | `EchoDMDSigmas` | 2 / 0 | `SIGMAS` |
| [🎯 STG Guider](docs-cn/ports-04.md#node-31) | `LTX2STGGuider` | 7 / 12 | `GUIDER` |
| [🎲 LTX Tiled Sampler](docs-cn/ports-04.md#node-32) | `LTXTiledSampler` | 5 / 8 | `LATENT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# 10s-comfy-nodes-offline

Offline-ready, memory-guarded repackaging of [10S-Comfy-nodes](https://github.com/TenStrip/10S-Comfy-nodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`27` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `3` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

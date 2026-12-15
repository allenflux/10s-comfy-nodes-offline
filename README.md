# 10S Comfy Nodes

简体中文 · [English](README.en.md)

## 简介

为 LTX 视频生成提供参考图引导、人脸特征约束和动作幅度控制。

**主要功能**

- 自动裁切参考人脸，可调留白与缩放
- 用 `identity_strength` 控制参考人像的影响
- 支持第二张参考图与空间约束

<details>
<summary>常用参数的可选值</summary>

- [🧑 LTX Face Identity Reinforcer](docs-cn/ports-02.md#node-13) · `placement_mode`  
  `i2v_safe` · `t2v_overlap` · `prefix`

</details>

<a name="catalog"></a>

[查看全部 32 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用参考人像引导视频生成</summary>

把参考人像接入 LTX 视频工作流，检测人脸后调节引导强度。固定种子，逐帧检查转头或快速运动时五官的变化。

相关节点　[🔍 LTX Face Detector](docs-cn/ports-02.md#node-11) · [🧑 LTX Face Identity Reinforcer](docs-cn/ports-02.md#node-13)

![用参考人像引导视频生成](docs-cn/art/workflow.svg)

![🔍 LTX Face Detector 接线图](docs-cn/art/node-011.svg)

</details>

<details>
<summary>自定义噪声序列</summary>

在 `custom` 模式下读取从 `1.0` 递减到 `0.0` 的七个噪声值。

示例节点　[🌀 Echo DMD Sigmas](docs-cn/ports-03.md#node-30)

![自定义噪声序列](docs-cn/art/node-030.svg)

</details>

## ComfyUI 工作流

[自定义噪声序列 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/136-echo-sigma-schedule.json)

预览文本应包含 `0.2500`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install 10s-comfy-nodes-offline@1.10.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🧑 LTX Face Identity Reinforcer`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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

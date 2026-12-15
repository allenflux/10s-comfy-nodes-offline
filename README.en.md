# 10S Comfy Nodes

[简体中文](README.md) · English

## About

Guide character identity and motion in LTX video generation with a reference portrait, face detection and adjustable guidance.

**Features**

- Crop reference faces with adjustable padding and zoom
- Control identity guidance with `identity_strength`
- Use a second reference image and spatial gating

<details>
<summary>Supported options for common parameters</summary>

- [🧑 LTX Face Identity Reinforcer](docs-en/ports-02.md#node-13) · `placement_mode`  
  `i2v_safe` · `t2v_overlap` · `prefix`

</details>

<a name="catalog"></a>

[Browse all 32 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Guide video generation with a portrait</summary>

1. Connect a reference portrait.
2. Enable face detection.
3. Adjust reference guidance.
4. Compare the sampled frames.

Nodes · [🔍 LTX Face Detector](docs-en/ports-02.md#node-11) · [🧑 LTX Face Identity Reinforcer](docs-en/ports-02.md#node-13)

![Guide video generation with a portrait (Chinese diagram)](docs-cn/art/workflow.svg)

![🔍 LTX Face Detector wiring diagram](docs-cn/art/node-011.svg)

</details>

<details>
<summary>Define a sigma schedule</summary>

The `custom` preset reads seven descending sigma values from `1.0` to `0.0`.

Example node · [🌀 Echo DMD Sigmas](docs-en/ports-03.md#node-30)

![Define a sigma schedule](docs-cn/art/node-030.svg)

</details>

## ComfyUI workflow

[Define a sigma schedule · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/136-echo-sigma-schedule.json)

The preview should contain `0.2500`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install 10s-comfy-nodes-offline@1.10.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🧑 LTX Face Identity Reinforcer`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)

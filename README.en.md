# Experiments

[简体中文](README.md) · English

## About

Blend model weights by block or SDXL transformer layer and explore how noise tone mapping and CFG rescaling affect the image.

**Features**

- Set a separate blend ratio for each model block
- Blend SDXL weights by transformer layer
- Experiment with noise tone mapping and CFG rescaling

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Blend model weights by layer</summary>

Nodes · [ModelMergeBlockNumber](docs-en/ports-01.md#node-5)

![Blend model weights by layer (Chinese diagram)](docs-cn/art/workflow.svg)

![ModelMergeBlockNumber wiring diagram](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

Start with [ModelMergeBlockNumber](docs-en/ports-01.md#node-5).

1. Load two models with matching architectures.
2. Choose the layers to blend.
3. Set a ratio for each layer.
4. Compare outputs with a fixed seed.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-experiments-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `ModelMergeBlockNumber`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)

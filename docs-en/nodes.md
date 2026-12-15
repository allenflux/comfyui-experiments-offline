# Experiments · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### custom_node_experiments

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ModelSamplerTonemapNoiseTest](ports-01.md#node-1) | `ModelSamplerTonemapNoiseTest` | 2 / 0 | `MODEL` |
| [ReferenceOnlySimple](ports-01.md#node-2) | `ReferenceOnlySimple` | 3 / 0 | `MODEL` · `LATENT` |
| [RescaleClassifierFreeGuidanceTest](ports-01.md#node-3) | `RescaleClassifierFreeGuidanceTest` | 2 / 0 | `MODEL` |
| [TonemapNoiseWithRescaleCFG](ports-01.md#node-4) | `TonemapNoiseWithRescaleCFG` | 3 / 0 | `MODEL` |

<a name="group-2"></a>

### model/merging

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ModelMergeBlockNumber](ports-01.md#node-5) | `ModelMergeBlockNumber` | 32 / 0 | `MODEL` |
| [ModelMergeSDXLDetailedTransformers](ports-01.md#node-6) | `ModelMergeSDXLDetailedTransformers` | 876 / 0 | `MODEL` |
| [ModelMergeSDXLTransformers](ports-01.md#node-7) | `ModelMergeSDXLTransformers` | 106 / 0 | `MODEL` |

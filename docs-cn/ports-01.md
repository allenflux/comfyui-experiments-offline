# ComfyUI\_experiments · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ModelSamplerTonemapNoiseTest](#node-1) | `ModelSamplerTonemapNoiseTest` | 2 / 0 | `MODEL` |
| [ReferenceOnlySimple](#node-2) | `ReferenceOnlySimple` | 3 / 0 | `MODEL` · `LATENT` |
| [RescaleClassifierFreeGuidanceTest](#node-3) | `RescaleClassifierFreeGuidanceTest` | 2 / 0 | `MODEL` |
| [TonemapNoiseWithRescaleCFG](#node-4) | `TonemapNoiseWithRescaleCFG` | 3 / 0 | `MODEL` |
| [ModelMergeBlockNumber](#node-5) | `ModelMergeBlockNumber` | 32 / 0 | `MODEL` |
| [ModelMergeSDXLDetailedTransformers](#node-6) | `ModelMergeSDXLDetailedTransformers` | 876 / 0 | `MODEL` |
| [ModelMergeSDXLTransformers](#node-7) | `ModelMergeSDXLTransformers` | 106 / 0 | `MODEL` |

<a name="node-1"></a>

### ModelSamplerTonemapNoiseTest

工作流标识 `ModelSamplerTonemapNoiseTest`　·　菜单 `custom_node_experiments`

```mermaid
flowchart LR
    N["ModelSamplerTonemapNoiseTest"]
    A["model · MODEL<br/>multiplier · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `multiplier` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### ReferenceOnlySimple

工作流标识 `ReferenceOnlySimple`　·　菜单 `custom_node_experiments`

```mermaid
flowchart LR
    N["ReferenceOnlySimple"]
    A["model · MODEL<br/>reference · LATENT<br/>batch_size · INT"] -->|必填| N
    N -->|输出| Z["MODEL<br/>LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `reference` | `LATENT` | 潜空间样本 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### RescaleClassifierFreeGuidanceTest

工作流标识 `RescaleClassifierFreeGuidanceTest`　·　菜单 `custom_node_experiments`

```mermaid
flowchart LR
    N["RescaleClassifierFreeGuidanceTest"]
    A["model · MODEL<br/>multiplier · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### TonemapNoiseWithRescaleCFG

工作流标识 `TonemapNoiseWithRescaleCFG`　·　菜单 `custom_node_experiments`

```mermaid
flowchart LR
    N["TonemapNoiseWithRescaleCFG"]
    A["model · MODEL<br/>tonemap_multiplier · FLOAT<br/>rescale_multiplier · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `tonemap_multiplier` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `rescale_multiplier` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### ModelMergeBlockNumber

工作流标识 `ModelMergeBlockNumber`　·　菜单 `model/merging`

```mermaid
flowchart LR
    N["ModelMergeBlockNumber"]
    A["model1 · MODEL<br/>model2 · MODEL<br/>time_embed. · FLOAT<br/>label_emb. · FLOAT<br/>另有 28 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `time_embed.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `label_emb.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.10.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.11.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.10.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.11.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `out.` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### ModelMergeSDXLDetailedTransformers

工作流标识 `ModelMergeSDXLDetailedTransformers`　·　菜单 `model/merging`

```mermaid
flowchart LR
    N["ModelMergeSDXLDetailedTransformers"]
    A["model1 · MODEL<br/>model2 · MODEL<br/>time_embed. · FLOAT<br/>label_emb. · FLOAT<br/>另有 872 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `time_embed.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `label_emb.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.0.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.1.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.2.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.3.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.6.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.norm1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn1.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn1.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn1.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn1.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.ff.net` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.norm2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn2.to_q` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn2.to_k` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn2.to_v` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.attn2.to_out` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.norm3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.6.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.7.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.8.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `out.` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-7"></a>

### ModelMergeSDXLTransformers

工作流标识 `ModelMergeSDXLTransformers`　·　菜单 `model/merging`

```mermaid
flowchart LR
    N["ModelMergeSDXLTransformers"]
    A["model1 · MODEL<br/>model2 · MODEL<br/>time_embed. · FLOAT<br/>label_emb. · FLOAT<br/>另有 102 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model1` | `MODEL` | 扩散模型 |
| 必填 | `model2` | `MODEL` | 扩散模型 |
| 必填 | `time_embed.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `label_emb.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.0.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.1.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.2.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.3.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.4.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.5.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.6.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.7.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `input_blocks.8.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `middle_block.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.0.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.1.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.2.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.3.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.4.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.5.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.6.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.7.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.8.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.2.1.transformer_blocks.9.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.3.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.4.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.5.1.transformer_blocks.1.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.6.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.7.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `output_blocks.8.0.` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `out.` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)

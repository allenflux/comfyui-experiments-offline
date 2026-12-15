# Experiments

简体中文 · [English](README.en.md)

## 简介

按模型块或 SDXL Transformer 层混合权重，并提供参考图引导、噪声色调映射和 CFG 重标定实验。

**主要功能**

- 为模型不同区块单独设置混合比例
- 支持按 SDXL Transformer 层混合权重
- 提供噪声色调映射和 CFG 重标定工具

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>分层混合两个模型的权重</summary>

相关节点　[ModelMergeBlockNumber](docs-cn/ports-01.md#node-5)

![分层混合两个模型的权重](docs-cn/art/workflow.svg)

![ModelMergeBlockNumber 接线图](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

在画布上添加 [ModelMergeBlockNumber](docs-cn/ports-01.md#node-5)。

加载两个架构相同的模型，为不同层分别设置混合比例。保持提示词和种子相同，每次只改一组权重，比较构图、明暗和细节的变化。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-experiments-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `ModelMergeBlockNumber`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-experiments-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_experiments](https://github.com/comfyanonymous/ComfyUI_experiments) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`5` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

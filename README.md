# Viggle Remake LongVideo

简体中文 · [English](README.en.md)

## 简介

为 Viggle Remake 提供长视频人物替换流程。

**主要功能**

- 用 `context_length` 和 `context_overlap` 设置长视频窗口及重叠长度
- 通过 `fuse_method` 选择相邻窗口的融合方式
- 可配合四张参考图和音频使用

<details>
<summary>常用参数的可选值</summary>

- [Viggle Remake Long Video by神棍](#node-2) · `fuse_method`  
  `pyramid` · `relative` · `flat` · `overlap-linear`

</details>

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>分段替换长视频中的人物</summary>

相关节点　[Viggle Remake Conditioning by神棍](#node-1) · [Viggle Remake Long Video by神棍](#node-2)

![分段替换长视频中的人物](docs-cn/art/workflow.svg)

![Viggle Remake Conditioning by神棍 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Viggle Remake Conditioning by神棍](#node-1)。

处理长视频时，先用原片和人物参考图设定替换条件，再设置采样窗口与重叠帧数。预览片段交界处，检查人物动作是否连贯。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-viggle-remake-longvideo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Viggle Remake Long Video by神棍`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Viggle Remake Conditioning by神棍</summary>

工作流标识 `ViggleRemakeConditioningByShenGun`　·　菜单 `Viggle Remake (by神棍)`

![Viggle Remake Conditioning by神棍 · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `source` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `ref_1` | `IMAGE` | 图像批次 |
| 必填 | `pins` | `STRING` | 文本 |
| 必填 | `frames` | `INT` | 90 ～ 10000 |
| 必填 | `short_edge` | `INT` | 480 ～ 736 |
| 可选 | `audio` | `AUDIO` | 音频 |
| 可选 | `ref_2` | `IMAGE` | 图像批次 |
| 可选 | `ref_3` | `IMAGE` | 图像批次 |
| 可选 | `ref_4` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `latent` | `LATENT` | 潜空间样本 |

</details>

<a name="node-2"></a>

<details>
<summary>Viggle Remake Long Video by神棍</summary>

工作流标识 `ViggleRemakeLongVideoByShenGun`　·　菜单 `Viggle Remake (by神棍)`

![Viggle Remake Long Video by神棍 · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `keyframe_until` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `context_length` | `INT` | 22 ～ 16384 |
| 必填 | `context_overlap` | `INT` | 5 ～ 16384 |
| 必填 | `fuse_method` | `COMBO` | 下拉选项 |
| 必填 | `freenoise` | `BOOLEAN` | 布尔值 |
| 必填 | `split_conds_to_windows` | `BOOLEAN` | 布尔值 |
| 必填 | `slice_source` | `BOOLEAN` | 布尔值 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

</details>

<a name="node-3"></a>

<details>
<summary>Viggle Remake Noise by神棍</summary>

工作流标识 `ViggleRemakeNoiseByShenGun`　·　菜单 `Viggle Remake (by神棍)`

![Viggle Remake Noise by神棍 · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `NOISE` | `NOISE` | — |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-viggle-remake-longvideo-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Viggle-Remake-LongVideo](https://github.com/SGUN-father/ComfyUI-Viggle-Remake-LongVideo.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

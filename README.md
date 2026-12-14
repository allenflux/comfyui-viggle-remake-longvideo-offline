# Viggle Remake LongVideo

为 Viggle Remake 提供长视频人物替换流程。将源视频、参考图和原始音频编码为条件，再通过长视频节点分段处理，衔接相邻片段。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["准备长视频与参考图"] --> B["编码人物替换条件"] --> C["设置窗口长度与重叠量"] --> D["分窗采样检查衔接"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-viggle-remake-longvideo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Viggle Remake Conditioning by神棍**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Viggle Remake Conditioning by神棍](#node-1) | `ViggleRemakeConditioningByShenGun` | 9 / 4 | `CONDITIONING` · `LATENT` |
| [Viggle Remake Long Video by神棍](#node-2) | `ViggleRemakeLongVideoByShenGun` | 8 / 0 | `MODEL` |
| [Viggle Remake Noise by神棍](#node-3) | `ViggleRemakeNoiseByShenGun` | 2 / 0 | `NOISE` |

<a name="node-1"></a>

### Viggle Remake Conditioning by神棍

工作流标识 `ViggleRemakeConditioningByShenGun`　·　菜单 `Viggle Remake (by神棍)`

```mermaid
flowchart LR
    N["Viggle Remake Conditioning by神棍"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>source · IMAGE<br/>另有 5 项"] -->|必填| N
    B["audio · AUDIO<br/>ref_2 · IMAGE<br/>ref_3 · IMAGE<br/>ref_4 · IMAGE"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### Viggle Remake Long Video by神棍

工作流标识 `ViggleRemakeLongVideoByShenGun`　·　菜单 `Viggle Remake (by神棍)`

```mermaid
flowchart LR
    N["Viggle Remake Long Video by神棍"]
    A["model · MODEL<br/>keyframe_until · FLOAT<br/>context_length · INT<br/>context_overlap · INT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-3"></a>

### Viggle Remake Noise by神棍

工作流标识 `ViggleRemakeNoiseByShenGun`　·　菜单 `Viggle Remake (by神棍)`

```mermaid
flowchart LR
    N["Viggle Remake Noise by神棍"]
    A["positive · CONDITIONING<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["NOISE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `NOISE` | `NOISE` | — |

<a name="original"></a>

## 原版说明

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

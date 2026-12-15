# Viggle Remake LongVideo

[简体中文](README.md) · English

## About

Process long Viggle Remake clips in overlapping windows. Use reference images to guide character replacement and tune the transition between windows.

**Features**

- Window size and overlap controls for long clips
- Selectable blending methods for overlapping windows
- Support for four reference images and an audio track

<details>
<summary>Supported options for common parameters</summary>

- [Viggle Remake Long Video by神棍](#node-2) · `fuse_method`  
  `pyramid` · `relative` · `flat` · `overlap-linear`

</details>

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Replace a character across overlapping windows</summary>

Nodes · [Viggle Remake Conditioning by神棍](#node-1) · [Viggle Remake Long Video by神棍](#node-2)

![Replace a character across overlapping windows (Chinese diagram)](docs-cn/art/workflow.svg)

![Viggle Remake Conditioning by神棍 wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Viggle Remake Conditioning by神棍](#node-1).

1. Prepare the clip and reference image.
2. Encode character replacement conditions.
3. Set window length and overlap.
4. Sample each window and review transitions.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-viggle-remake-longvideo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Viggle Remake Long Video by神棍`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Viggle Remake Conditioning by神棍</summary>

Workflow ID `ViggleRemakeConditioningByShenGun` · Menu `Viggle Remake (by神棍)`

![Viggle Remake Conditioning by神棍 · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `source` | `IMAGE` | Image batch |
| Required | `prompt` | `STRING` | Text |
| Required | `ref_1` | `IMAGE` | Image batch |
| Required | `pins` | `STRING` | Text |
| Required | `frames` | `INT` | 90 to 10000 |
| Required | `short_edge` | `INT` | 480 to 736 |
| Optional | `audio` | `AUDIO` | Audio |
| Optional | `ref_2` | `IMAGE` | Image batch |
| Optional | `ref_3` | `IMAGE` | Image batch |
| Optional | `ref_4` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `latent` | `LATENT` | Latent samples |

</details>

<a name="node-2"></a>

<details>
<summary>Viggle Remake Long Video by神棍</summary>

Workflow ID `ViggleRemakeLongVideoByShenGun` · Menu `Viggle Remake (by神棍)`

![Viggle Remake Long Video by神棍 · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `keyframe_until` | `FLOAT` | 0.0 to 1.0 |
| Required | `context_length` | `INT` | 22 to 16384 |
| Required | `context_overlap` | `INT` | 5 to 16384 |
| Required | `fuse_method` | `COMBO` | Dropdown |
| Required | `freenoise` | `BOOLEAN` | Boolean |
| Required | `split_conds_to_windows` | `BOOLEAN` | Boolean |
| Required | `slice_source` | `BOOLEAN` | Boolean |
| Output 1 | `model` | `MODEL` | Diffusion model |

</details>

<a name="node-3"></a>

<details>
<summary>Viggle Remake Noise by神棍</summary>

Workflow ID `ViggleRemakeNoiseByShenGun` · Menu `Viggle Remake (by神棍)`

![Viggle Remake Noise by神棍 · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `seed` | `INT` | Integer |
| Output 1 | `NOISE` | `NOISE` | — |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)

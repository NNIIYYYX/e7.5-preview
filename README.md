# Cracked Bird Upgrade

Bird autofocus for the Nikon Z8: a finder and an examiner that work together, bird recognition in single-point AF, and RAW pre-release capture. [中文说明](#中文说明)

## What it does

| | |
| :--- | :--- |
| **Bird AF** | The finder looks for birds in the whole picture on the main path. The examiner takes a closer look at each find on the second accelerator and gives body, head and eyes. |
| **Single-point AF** | With the subject set to Birds, the camera also recognizes the bird at the single point and moves to its eye, as in the wide areas. |
| **RAW pre-release capture** | C15, C30, C60 and C120 record the frames from before the full press as RAW, RAW + JPEG or JPEG, as Image quality says. |
| **One switch** | The first row of the setup menu: `Enable Bird AF Boost (beta)`. On hands all three to the upgrade; Off gives the behavior of the stock firmware. |
| **A button for it** | Custom controls (shooting), f2, offers the switch as the last function of a button, for each bank. |

The best hit of the finder lies on the bird in 92.7 % of sharp and 88.9 % of out-of-focus pictures; the network of the camera reaches 72.8 % and 56.9 % ([source](https://github.com/YCX81/expeed7-models)).

## What is here

| File | SHA-256 |
| :--- | :--- |
| `FWEXT/BIRDFIND.BIN`, the finder | `cd2a44c3965b6a6f5eca720b28194cf28fa92a8b2339193443a6a7964de100de` |
| `FWEXT/BIRDEXAM.BIN`, the examiner | `52ee1a036913483bfb2e076f8e11887a65ef9761c4cc5e7d7e791c8972e6b23f` |

The firmware is not part of this repository. The two networks belong together and need firmware that has the bird module, such as a build of [z8-extended](https://github.com/YCX81/z8-extended) with `bird-af`. Single-point AF, RAW pre-release capture and the button come with the Cracked Bird Upgrade firmware.

[`e7.5-preview/`](e7.5-preview/) keeps the earlier single network and its description.

## Setting up

1. Copy the folder `FWEXT` with both files to the root of a memory card, and leave the card in the camera.
2. Set the subject to **Birds**. The switch starts as On.
3. Pick any of these AF areas: single point, wide S, L, C1 or C2, auto, 3D or subject tracking. Dynamic areas work as in the stock firmware.

### Single-point AF

Put the point on the bird. The frame goes to the eye, the head or the body, whichever the networks see. Without a bird at the point the camera focuses on the point itself.

### RAW pre-release capture

1. Choose C15, C30, C60 or C120, and the time before the release in *Pre-release capture options*.
2. Choose RAW or RAW + JPEG in *Image quality*, and HE or HE★ in *RAW recording*. Lossless is recorded as HE★.
3. Half-press fills the buffer, the full press keeps it. Let the card finish before you take it out.

| Mode | RAW |
| :--- | :--- |
| C15, C30 | FX 8256 × 5504, or DX 5392 × 3592 |
| C60 | DX 5392 × 3592 |
| C120 | FX angle of view, 4128 × 2752 |

RAW pre-release capture needs no file on the card.

### Turning it off

Use the switch, its button, or an empty file `SAFE.FLAG` in the root of the card. A setting of the switch counts from the end of the burst that is running.

## Limits

- The camera's buffer sets the length of a RAW burst; HE lasts longest.
- C120 RAW opens in NX Studio. Adobe DNG Converter 18.1.1 did not convert it.
- When a NEF cannot be written, the rest of that series is saved as JPEG.
- Resetting all camera settings turns the switch on and clears its button.
- The upgrade has been checked by building it and by reading its machine code. It has not yet been proven on a camera.

## Credits

- Bird module, networks and this upgrade: [Hayes](https://github.com/NNIIYYYX), on the base of [z8-extended](https://github.com/YCX81/z8-extended) by YCX81.
- RAW pre-release capture: adapted from [NikonFirmwarePatch](https://github.com/XinmiaoZhao/NikonFirmwarePatch) v0.5.2 by Xinmiao Zhao and contributors, GPL-3.0-only, changed on 2026-12-25.
- Single-point AF: after [z8-single-point-subject-detection](https://github.com/South-Bridge/z8-single-point-subject-detection) by South-Bridge, GPL-3.0, written anew on 2026-12-25.

## License

The networks are licensed under [CC BY-NC-SA 4.0](LICENSE): no commercial use, and derivatives carry the same license. Keep [NOTICE](NOTICE).

This project is independent of Nikon. Installing modified firmware is at your own risk; the files come without warranty of any kind.

---

# 中文说明

尼康 Z8 的鸟类对焦升级：两个网络配合找鸟和看清鸟，单点 AF 也能识别鸟，并支持 RAW 预拍摄。

## 功能

| | |
| :--- | :--- |
| **鸟类对焦** | 找鸟网络在主路上搜索整个画面；检查网络在副加速器上逐个细看，给出鸟身、鸟头和鸟眼。 |
| **单点 AF 识别** | 对象设为鸟时，单点 AF 也会识别对焦点上的鸟并对到眼睛，和宽区域一样。 |
| **RAW 预拍摄** | C15、C30、C60、C120 按"画质"设置，把全按快门之前的画面保存为 RAW、RAW + JPEG 或 JPEG。 |
| **一个开关** | 设定菜单第一行："开启鸟类对焦增强（beta）"。打开时由本升级接管以上三项，关闭时使用相机原有功能。 |
| **快捷键** | 自定义控制（拍摄）f2 的功能列表最后一项就是这个开关，每个设定库可以分别绑定。 |

找鸟网络的最高分结果落在鸟身上的比例：清晰画面 92.7%，失焦画面 88.9%；相机自带网络分别为 72.8% 和 56.9%（[数据来源](https://github.com/YCX81/expeed7-models)）。

## 仓库内容

| 文件 | SHA-256 |
| :--- | :--- |
| `FWEXT/BIRDFIND.BIN`，找鸟网络 | `cd2a44c3965b6a6f5eca720b28194cf28fa92a8b2339193443a6a7964de100de` |
| `FWEXT/BIRDEXAM.BIN`，检查网络 | `52ee1a036913483bfb2e076f8e11887a65ef9761c4cc5e7d7e791c8972e6b23f` |

本仓库不包含固件。两个网络成对使用，需要带鸟类模块的固件，例如启用了 `bird-af` 的 [z8-extended](https://github.com/YCX81/z8-extended)。单点 AF 识别、RAW 预拍摄和快捷键由 Cracked Bird Upgrade 固件提供。

[`e7.5-preview/`](e7.5-preview/) 保留了之前的单网络版本和它的说明。

## 使用

1. 把 `FWEXT` 文件夹连同两个文件复制到存储卡根目录，卡留在相机里。
2. 对象设为**鸟**。开关默认打开。
3. AF 区域可以选单点、宽区域 S / L / C1 / C2、自动、3D 跟踪或对象跟踪。动态区域沿用相机原有功能。

### 单点 AF

把对焦点放到鸟身上，对焦框会移到网络看到的眼睛、头或身体上。对焦点上没有鸟时，相机对焦在对焦点本身。

### RAW 预拍摄

1. 选择 C15、C30、C60 或 C120，并在"预拍摄选项"里设定快门前的时长。
2. "画质"选 RAW 或 RAW + JPEG，"RAW 记录"选高效率或高效率★。无损压缩会按高效率★记录。
3. 半按快门填充缓存，全按保存。等写入结束再取出存储卡。

| 模式 | RAW 尺寸 |
| :--- | :--- |
| C15、C30 | FX 8256 × 5504，或 DX 5392 × 3592 |
| C60 | DX 5392 × 3592 |
| C120 | FX 视角，4128 × 2752 |

RAW 预拍摄不需要存储卡上的文件。

### 关闭

用菜单开关、绑定的按键，或在存储卡根目录放一个名为 `SAFE.FLAG` 的空文件。连拍途中切换开关，会在这组连拍结束后生效。

## 适用范围

- RAW 连拍的张数由相机缓存决定，高效率格式最长。
- C120 的 RAW 可以用 NX Studio 打开；Adobe DNG Converter 18.1.1 不能转换。
- 某张 NEF 写入失败时，同一组连拍后面的画面保存为 JPEG。
- 重置相机全部设置后，开关回到打开，按键绑定清空。
- 本升级目前通过了编译和机器码核对，还没有在真机上验证。

## 署名

- 鸟类模块、网络和本升级：[Hayes](https://github.com/NNIIYYYX)，基于 YCX81 的 [z8-extended](https://github.com/YCX81/z8-extended)。
- RAW 预拍摄：改编自 Xinmiao Zhao 及贡献者的 [NikonFirmwarePatch](https://github.com/XinmiaoZhao/NikonFirmwarePatch) v0.5.2，GPL-3.0-only，2026-12-25 修改。
- 单点 AF：参照 South-Bridge 的 [z8-single-point-subject-detection](https://github.com/South-Bridge/z8-single-point-subject-detection)，GPL-3.0，2026-12-25 重新编写。

## 许可

网络采用 [CC BY-NC-SA 4.0](LICENSE) 许可：禁止商用，衍生版本须采用相同许可，并保留 [NOTICE](NOTICE)。

本项目与尼康公司无关。刷写修改后的固件风险自负，文件不提供任何形式的担保。

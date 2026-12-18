# E7.5-preview

Retrained bird-detection weights for the Nikon Z8 (EXPEED 7, job 744). 中文说明见下方。

## About

E7.5-preview keeps the network of the original E7 model unchanged: the same layers, the same parameter count and a body of the same 1,543,726 bytes, so the camera does the same work per frame. Starting from the original weights, the trunk and both detection branches (one finds the bird, the other its head and eye) were trained together; only the input stem stays frozen and bit-identical to the original.

This is a preview: a better training method has been found, and the next version will be trained and fine-tuned with it.

## Results

E7.5-preview against the original E7, on test photos that no model trained on:

| Area | Benchmark | E7.5-preview | E7 |
| :--- | :--- | ---: | ---: |
| Overall | Overall score | **72.3** | 59.4 |
| Detection | Small birds | **90.1** | 80.9 |
| | Difficult field photos | **61.3** | 38.7 |
| | Unseen photographers | **87.0** | 70.3 |
| | Forest detection AP | **67.4** | 7.7 |
| Eye AF | Eye localization | **80.6** | 54.2 |
| | Dark-eye localization | **68.6** | 30.2 |
| Robustness | Foreground occlusion | **67.4** | 43.6 |
| | False eyes ↓ | **0.0** | 12.9 |
| | False triggers on empty scenes ↓ | **8.9** | 29.8 |

Percentages, except Forest detection AP (AP × 100). Lower is better where marked ↓. Every difference is significant at the 5 % level in a paired test.

Each photo is scaled to 384×256 as in the camera, the network runs in the accelerator's own half-precision arithmetic, and the original decoder reads its output; the lock is chosen by an offline selector that follows the firmware's rules. Test and training photos are kept apart by source ID, by pixels and by whole picture.

## Training

- **Photos:** 51,573, among them NABirds 27,709, OpenImages 11,207, bird-free scenes 4,491, CUB 3,527, FBD-SV-2024 1,400, reboxed iNaturalist and Wikimedia birds 1,289, OpenImages at 384×256 1,254, Wikimedia Commons silhouettes 355, forest-bird-af 336 and Z8 photos of dense reeds 5.
- **Labels:** human labels first; where they are missing, at least two external models must agree, among them GroundingDINO, Qwen2.5-VL, VLPart and eye-pose models.
- **Method:** supervised learning on those labels for over 40 million training views. No output of E7 serves as a target.

## Files

| File | SHA-256 |
| :--- | :--- |
| `PCNNP744_E75_PREVIEW.BIN` | `7b7e8886e41bdfbd3aa8117e5f66eab56bb922806d5cd2cef5884a1bcb5bc820` |

The file is a 64-byte Z8M1 header followed by the job 744 body (SHA-256 `ca275b0054df6625b9da3e3abef39f246bc30559c67cf61d73837146a903eda5`). A firmware packing tool that accepts Z8M1 model files replaces the body of job 744 with it and leaves everything else in place.

## Statement

- This project is independent. It is not affiliated with, sponsored or endorsed by Nikon; Nikon and Z8 name the camera it works with.
- Commercial use is not permitted: selling the model, distributing it for a fee, bundling it in paid firmware packages, products or services, or offering paid packing or flashing with it all need the author's written permission.
- Installing modified firmware is at your own risk. The model comes without warranty of any kind.

## License

E7.5-preview is licensed under [CC BY-NC-SA 4.0](LICENSE): no commercial use, and every derivative carries the same license. The input stem keeps the original weights; the original firmware is not part of this repository.

Redistributions and derivatives keep [NOTICE](NOTICE) and credit the work as:

> Based on E7.5-preview by Hayes (https://github.com/NNIIYYYX/e7.5-preview). Changes: …

For commercial licensing, contact the author through [Issues](https://github.com/NNIIYYYX/e7.5-preview/issues).

---

# E7.5-preview（中文）

尼康 Z8（EXPEED 7，744 号任务）鸟类识别模型的重训练权重。

## 简介

E7.5-preview 沿用原厂 E7 模型的网络结构：层、参数量和 1,543,726 字节的权重体都与原厂一致，相机每帧的计算量不变。训练以原厂权重为起点，对主干网络和两个检测分支（一个负责找鸟，一个负责鸟头和鸟眼）做了联合训练，只有最前端的 stem 层保持冻结，与原厂逐位相同。

这是一个预览版：训练过程中找到了更好的训练方法，接下来会用新方法重新训练和微调。

## 测试结果

E7.5-preview 对比原厂 E7，测试图片均未参与任何模型的训练：

| 维度 | 评测项 | E7.5-preview | E7 |
| :--- | :--- | ---: | ---: |
| 综合 | 综合评分 | **72.3** | 59.4 |
| 检测 | 小目标检测 | **90.1** | 80.9 |
| | 实拍难例 | **61.3** | 38.7 |
| | 域外泛化 | **87.0** | 70.3 |
| | 林地检测 AP | **67.4** | 7.7 |
| 眼部对焦 | 眼部定位 | **80.6** | 54.2 |
| | 暗眼定位 | **68.6** | 30.2 |
| 鲁棒性 | 前景遮挡 | **67.4** | 43.6 |
| | 伪眼误检 ↓ | **0.0** | 12.9 |
| | 空场景误触发 ↓ | **8.9** | 29.8 |

除林地检测 AP（AP × 100）外均为百分比，标 ↓ 的项越低越好。每一项差异在配对检验中均达到 5% 显著水平。

每张图片和相机一样先缩放到 384×256，网络按芯片自身的半精度运算规则计算，输出由原厂解码方式读取；最终锁定哪个目标，由一个遵循固件规则的离线选择器决定。测试图片与训练图片按来源 ID、像素和整图三种方式隔离。

## 训练

- **照片：** 共 51,573 张，其中 NABirds 27,709、OpenImages 11,207、无鸟场景 4,491、CUB 3,527、FBD-SV-2024 1,400、重新标框的 iNaturalist 与 Wikimedia 鸟图 1,289、384×256 的 OpenImages 1,254、Wikimedia Commons 剪影 355、forest-bird-af 336、Z8 拍摄的密集芦苇 5。
- **标注：** 以人工标注为主；缺少人工标注时，须有至少两个外部模型意见一致，包括 GroundingDINO、Qwen2.5-VL、VLPart 和眼部关键点模型等。
- **方法：** 基于上述标注的监督学习，累计超过 4000 万个训练样本。E7 自身的输出没有被用作训练目标。

## 文件

| 文件 | SHA-256 |
| :--- | :--- |
| `PCNNP744_E75_PREVIEW.BIN` | `7b7e8886e41bdfbd3aa8117e5f66eab56bb922806d5cd2cef5884a1bcb5bc820` |

该文件由 64 字节的 Z8M1 文件头和 744 号任务的权重体组成（权重体 SHA-256 为 `ca275b0054df6625b9da3e3abef39f246bc30559c67cf61d73837146a903eda5`）。支持 Z8M1 模型文件的固件打包工具会用它替换 744 号任务的权重体，其余部分保持不动。

## 声明

- 本项目为独立项目，与尼康公司无关，未获得尼康的赞助或认可；文中出现的尼康和 Z8 仅用于说明适配的相机。
- 禁止商用：出售本模型、收费分发、打包进收费的固件包、产品或服务，或借本模型提供收费的打包、刷机服务，均须事先取得作者的书面许可。
- 刷写修改后的固件风险自负。本模型不提供任何形式的担保。

## 许可

E7.5-preview 采用 [CC BY-NC-SA 4.0](LICENSE) 许可：禁止商用，所有衍生版本须采用相同许可。stem 层保留原厂权重；本仓库不包含原厂固件。

转载或二次修改请保留 [NOTICE](NOTICE)，并按以下格式署名：

> 基于 Hayes 的 E7.5-preview（https://github.com/NNIIYYYX/e7.5-preview）。修改内容：……

商业授权请通过 [Issues](https://github.com/NNIIYYYX/e7.5-preview/issues) 联系作者。

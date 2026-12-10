# 介绍

&emsp;&emsp;随便制作的一些子节点

## 高级图像放大

![](images/高级图像放大预览.png)

### 说明

&emsp;&emsp;封装了一下ComfyUI_UltimateSDUpscale。观察到放大后的图像会有色偏，有时候是有益的有时候是有害的。想了想还是在最后加入了在LAB颜色空间进行的颜色匹配处理。

### 要求

- ComfyUI_UltimateSDUpscale

- ComfyUI_essentials

- 确保至少8G显存可用

### 参数设置

- ControlNet-Tile最好使用xinsir团队的ControlNet-Tile

- 放大模型：写实图像建议使用4x_foolhardy_Remacri。它比4x-UltraSharp更柔和、数码感更低——UltraSharp会在整张图上均匀撒一层锐化颗粒，平滑区域（皮肤、水面、布料暗部）被这些噪声掩盖，结构反而不容易看清；Remacri只在真正的边缘锐化，观感更接近照片。不过两者的区别并不显著，需要仔细看才能分辨：实测局部锐度约低20%，全局色彩和结构基本打平，色彩上的优劣会随图像内容波动，不适合作为选择依据。想要更锐利的观感仍然可以使用4x-UltraSharp。提升有限的原因是denoise 0.3的重绘已经主导了最终质感，超分模型只提供起点。

- 采样器和调度器需要根据实际情况调整

- 对于写实图像来说降噪可以调整到更高的数值，比如0.45。对于更加风格化的图像来说，数值可以低一些

- 其余参数已经过多次调试被设置到了合适的值，如步数、CFG、区块填充尺寸等等

## 人体结构保持

效果示例（Depth + TEED 0.2 + LineArt）：

![](images/styletransfer/DepthTEED.png)

### 说明

&emsp;&emsp;专门用于半写实风格到写实风格的迁移。迁移过程分三段控制：

- 前60%由 **Depth**（Depth Anything V2，ViT-L）控制，负责体积、几何和材质先验；
- 同一区间叠加 **TEED**（强度 0.2），负责弱边缘和整体结构；
- 后40%由 **LineArt** 控制，负责五官、瞳孔和细节边缘。

&emsp;&emsp;0.6 的分界是实测出来的：低于它，LineArt 占用的去噪区间太长，而 LineArt 对虚化、弱结构不敏感，漏掉的结构（比如手）会消失；等于 1.0（完全没有 LineArt）时，瞳孔形状会崩。

&emsp;&emsp;加入 Depth 是这一版最大的变化。纯边缘控制（TEED/HED）会把表面压平，模型只能照着轮廓画；Depth 提供体积后，模型会自己生成表面细节——布料织纹、水晶切面、亮片反光都会明显更多，脸部也会更规整（模型会按自己的先验摆正五官）。代价是对参考图刻意的不对称、独特表情的保真度会下降。

&emsp;&emsp;预处理器选型上，TEED对弱边缘的召回明显好于HED——参考图中被虚化掉的左手，HED的预处理图里没有对应线条，TEED能提出来，生成图也就把手补了回来，同时写实质感更强。HED 也可以作为备选，它的边缘更稀疏柔和，生成图会有一种更干净、清新的观感，代价是虚化、低对比区域的结构容易丢失。PiDi在瞳孔这类小尺度闭合边界上会生成很怪异的形状，不推荐；Canny、AnimeLineArt、M-LSD等模式我也都试过，面部或多或少缺少美感。

| 参考图像 | HED | TEED | PiDi |
| --- | --- | --- | --- |
| <img src="images/styletransfer/Reference.png" width="100%"> | <img src="images/styletransfer/HED.png" width="100%"> | <img src="images/styletransfer/TEED.png" width="100%"> | <img src="images/styletransfer/PiDi.png" width="100%"> |

纯 TEED 与加入 Depth 后的对比：

| 纯 TEED | Depth + TEED（0.2） |
| --- | --- |
| <img src="images/styletransfer/TEED.png" width="100%"> | <img src="images/styletransfer/DepthTEED.png" width="100%"> |

### 要求

- ComfyUI_essentials

- comfyui_controlnet_aux（Depth Anything V2 也由它提供，首次运行会自动下载 ViT-L 权重，约 1.3GB）

- ControlNet-Union最好使用xinsir团队的ControlNet-Union

- ComfyUI-MagickWand（可选，仅在下方 CLAHE 补细节方案中用到）

### 使用技巧

&emsp;&emsp;分界比例固定在 **0.6**，由子图内部的"浮点数（分界比）"节点统一控制。**改这一处即可，不要改三个 ControlNet 节点里的数值**——那些会被链接覆盖，看起来改了其实没生效。0.6~0.9 都能用，0.6 最稳。

&emsp;&emsp;**TEED 强度默认 0.2。** 0.2~0.3 没太大的差别；到 0.4 会开始改写物体颜色/材质（实测：黑沙发变棕、深蓝荷叶边变浅蓝），所以不建议超过 0.3。

&emsp;&emsp;**Depth 保持 1.0、区间 0~0.6。** 它才是材质细节的来源，不要为了压高光去降它；逆光、水面、镜面等高光多的图，在 0.2 下也可能过曝，建议后期压高光，而不是降 TEED。

&emsp;&emsp;预处理器参数保持默认即可：TEED 的 `safe_steps` 为 2，Depth 使用 ViT-L；两者的分辨率都由 `GetImageSize+` 自动匹配参考图。

&emsp;&emsp;如果觉得某些图"像线稿上色"，把 LineArt 强度从 1.0 降到 0.9，或把分界提到 0.65；不要动 Depth 和 TEED。

&emsp;&emsp;子图的输出除了正面/负面条件，还有 **Depth、TEED、LineArt 三张预处理图**，可以直接接预览节点检查结构有没有丢，不用等生成完才发现。

&emsp;&emsp;如果半写实参考图中有不太喜欢的内容，可以在 Image Canvas 中进行编辑，把不需要的内容手动去除。

#### 缺失结构：CLAHE 增强 + 遮罩合成（旧版 HED 方案）

&emsp;&emsp;早期用 HED 时，虚化的左手在预处理图里没有线条，于是用 CLAHE 先对参考图做增强，再用 Mask Editor（吸管 + 橡皮擦）画出缺失的结构，通过遮罩合成把它补到 HED 预处理图上，这样生成图就有手了。截图中的"差分图像"和"合成图像（遮罩）"节点来自旧版子图。

| 补全后的生成图 | ComfyUI 操作界面 |
| --- | --- |
| <img src="images/styletransfer/HED_CLAHE_MaskCompose.png" width="100%"> | <img src="images/styletransfer/HED_CLAHE_MaskCompose_ComfyUIExample.png" width="100%"> |

&emsp;&emsp;现在默认的 Depth + TEED 一般能直接召回这类弱结构，所以子节点里已经不再包含 CLAHE 和遮罩合成节点；只有遇到它们也漏掉的图，再手动按上面的方式处理。

&emsp;&emsp;子图里还保留了两个可选的 LoadImage 占位节点（TEED/LineArt 预处理图像），用于特殊情况。它们默认没有接线，需要手动连到对应的 ControlNet 才会生效。


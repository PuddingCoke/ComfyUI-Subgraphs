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

- 放大模型最好使用4x-UltraSharp

- 采样器和调度器需要根据实际情况调整

- 对于写实图像来说降噪可以调整到更高的数值，比如0.45。对于更加风格化的图像来说，数值可以低一些

- 其余参数已经过多次调试被设置到了合适的值，如步数、CFG、区块填充尺寸等等

## 人体结构保持

![](images/人体结构保持预览.png)

### 说明

&emsp;&emsp;专门用于半写实风格到写实风格的迁移的一个子节点，我感觉效果还不错。迁移过程分两阶段控制：前60%由TEED控制，负责锁定整体结构和弱边缘；后40%由LineArt控制，负责五官和细节。子节点中默认的0.6分界比例是我测试出来的一个黄金比例。

&emsp;&emsp;预处理器选型上，TEED对弱边缘的召回明显好于HED——参考图中被虚化掉的左手，HED的预处理图里没有对应线条，TEED能提出来，生成图也就把手补了回来，同时写实质感更强。HED 也可以作为备选，它的边缘更稀疏柔和，生成图会有一种更干净、清新的观感，代价是虚化、低对比区域的结构容易丢失。PiDi在瞳孔这类小尺度闭合边界上会生成很怪异的形状，不推荐；Canny、AnimeLineArt、M-LSD等模式我也都试过，面部或多或少缺少美感。

| 参考图像 | HED | TEED | PiDi |
| --- | --- | --- | --- |
| <img src="images/styletransfer/Reference.png" width="100%"> | <img src="images/styletransfer/HED.png" width="100%"> | <img src="images/styletransfer/TEED.png" width="100%"> | <img src="images/styletransfer/PiDi.png" width="100%"> |

### 要求

- ComfyUI_essentials

- comfyui_controlnet_aux

- ControlNet-Union最好使用xinsir团队的ControlNet-Union

- ComfyUI-MagickWand（可选，仅在下方 CLAHE 补细节方案中用到）

### 使用技巧

&emsp;&emsp;分界比例：0.6~0.9 都能用，个人认为 0.6 是最好的——它在保住弱结构的同时，给 LineArt 留了足够的收细节时间。低于 0.6 时 LineArt 占用的去噪区间太长，而 LineArt 对虚化、弱结构不敏感，参考图里漏掉的结构（比如手）就会消失；1.0 相当于完全没有 LineArt 控制，瞳孔形状会崩。

&emsp;&emsp;TEED 的 safe_steps 默认 2 即可。调大能保留更多弱边缘，但也更容易把背景杂物、衣料纹理一起锁住；调小则更接近 HED 那种干净的观感。

&emsp;&emsp;子图的输出除了正面条件和负面条件，还有 TEED、LineArt 两张预处理图，可以直接接预览节点检查结构有没有丢，不用等生成完才发现。

&emsp;&emsp;如果半写实参考图中有不太喜欢的内容，可以在 Image Canvas 中进行编辑，把不需要的内容手动去除。

#### 缺失结构：CLAHE 增强 + 遮罩合成

&emsp;&emsp;早期用 HED 时，虚化的左手在预处理图里没有线条，于是用 CLAHE 先对参考图做增强，再用 Mask Editor（吸管 + 橡皮擦）画出缺失的结构，通过遮罩合成把它补到 HED 预处理图上，这样生成图就有手了。截图中的"差分图像"和"合成图像（遮罩）"节点来自旧版子图。

| 补全后的生成图 | ComfyUI 操作界面 |
| --- | --- |
| <img src="images/styletransfer/HED_CLAHE_MaskCompose.png" width="100%"> | <img src="images/styletransfer/HED_CLAHE_MaskCompose_ComfyUIExample.png" width="100%"> |

&emsp;&emsp;现在默认的 TEED 一般能直接召回这类弱结构，所以子节点里已经不再包含 CLAHE 和遮罩合成节点；只有遇到 TEED 也漏掉的图，再手动按上面的方式处理。

&emsp;&emsp;子图里还保留了两个可选的 LoadImage 占位节点（TEED/LineArt 预处理图像），用于特殊情况。它们默认没有接线，需要手动连到对应的 ControlNet 才会生效。


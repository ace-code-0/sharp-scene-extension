# SHARP Scene Extension

> 基于 ML-SHARP、Stable Diffusion 1.5 和 3D Gaussian Splatting 的交互式场景扩展系统。

## 1. 项目目标

从一张真实照片出发，利用 ML-SHARP 建立初始 3D Gaussian Splatting（3DGS）场景。

通过移动 PerspectiveCamera 观察场景，在发现空白、缺失或不完整的区域时，使用 Stable Diffusion 1.5 进行受控图像补全。审核通过的 Patch 会被合成回完整目标视角画面，再交给 ML-SHARP 对完整画面预测候选高斯，随后筛选新增区域对应的候选高斯，变换到场景世界坐标系并与原始场景合并。

整个过程允许反复进行：

1. 观察当前三维场景。
2. 发现需要补充的区域。
3. 提供内容描述和可选条件。
4. 使用 AI 生成补充图像。
5. 人工验收生成结果。
6. 使用 ML-SHARP 转换为 3DGS。
7. 将新高斯与原场景融合。
8. 移动相机，继续补充。

最终得到一个足以支持指定相机运动范围的三维场景，并从中渲染 6～12 张图像，用于制作立体光栅卡。

**本项目不追求完整的现实世界重建，只追求目标相机范围内足够真实、稳定的场景。**

## 2. 核心技术路线

```text
Original Photograph
        |
        v
    ML-SHARP
        |
        v
 Initial Gaussian Scene
        |
        v
 PerspectiveCamera
        |
        v
 Render Current View
        |
        v
 Identify Missing Region
        |
        v
 SD 1.5 Inpainting
        |
        v
 Human Review
        |
        v
 ML-SHARP Full-frame Prediction
        |
        v
 Candidate Gaussian Extraction
        |
        v
 Coordinate Transformation
        |
        v
 Gaussian Scene Merge
        |
        v
 Multi-view Inspection
        |
        +------ Repeat
        |
        v
 Final 3DGS
        |
        v
 6-12 Perspective Views
```

## 3. 技术组件

### 3.1 ML-SHARP

职责：

- 从原始照片生成初始 3DGS。
- 从 AI 补充后的图片生成新的 3DGS。
- 提供高斯位置、旋转、尺度、颜色和不透明度等信息。

重要原则：

不重新实现 ML-SHARP 已经完成的单图三维预测和深度反投影。

优先复用 ML-SHARP 的 Python API，而不是依赖 CLI 自动读取图片 EXIF。

### 3.2 PerspectiveCamera

PerspectiveCamera 是整个系统的统一相机定义。

每次图像生成都必须关联一份明确的相机参数：

- Image width / height
- Focal length in pixels
- Camera intrinsic matrix
- Camera position
- Camera rotation
- Projection parameters

焦距不能依赖 AI 图片的 EXIF 信息。

对于垂直视场角为 `fov_y` 的居中透视相机：

```python
f_px = height / (2 * tan(fov_y / 2))
```

生成图片继承当前 PerspectiveCamera 的相机参数。

如果图像发生裁切、缩放或分辨率变化，必须同步调整内参。

ML-SHARP 当前使用的 `f_px` 接口需要在集成时确认其对非居中主点、非方形像素等情况的支持范围。

### 3.3 Stable Diffusion 1.5

职责：生成符合当前场景需求的补充图像。

主要使用：

- SD 1.5 Inpainting
- ControlNet
- IP-Adapter
- Prompt

所有控制条件均为可选输入，不要求每次生成同时提供。

可选输入包括：

| 输入 | 用途 |
|---|---|
| Depth Map | 控制几何深度和空间布局 |
| Normal Map | 控制表面方向 |
| Lighting | 辅助控制光照 |
| Edge Map | 控制轮廓和结构 |
| Protected Mask | 指定不可修改的区域 |
| Transition Mask | 指定边缘衔接区域 |
| Texture Reference | 提供真实纹理参考 |
| Content Description | 描述需要生成的内容 |

用户可以根据具体任务自由组合这些条件。

没有提供某种条件时，系统不应强制生成或伪造该条件。

ControlNet 等生成条件属于软引导，不等同于严格的几何约束。

真正不可修改的区域必须由程序在生成后及高斯融合时保护。

### 3.4 ComfyUI

ComfyUI 可以承担：

- SD 1.5 工作流管理。
- ControlNet 模型选择。
- IP-Adapter 参考图输入。
- Inpainting。
- 生成结果预览。
- 人工验收。

但高斯场景管理、相机管理、坐标变换和融合应由独立的 Python 核心模块负责。

ComfyUI 不是整个系统的数据管理中心。

## 4. 相机与生成图像的一致性

生成图像虽然没有真实相机 EXIF，但不意味着它没有相机参数。

生成图像被定义为当前 PerspectiveCamera 下的虚拟拍摄结果。

例如：

```python
camera = {
    "width": 512,
    "height": 512,
    "f_px": 500.0,
    "position": [...],
    "rotation": [...],
}
```

上述数值仅为示例。

SD 1.5 生成图像后，继续使用同一份相机参数调用 ML-SHARP。

不能让 SHARP 对生成图片再次随意猜测焦距。

需要注意：赋予图片相机参数，并不意味着 SD 生成的内容必然符合严格的透视几何。生成结果仍然需要人工和多视角验证。

## 5. 高斯提取与融合

这是项目中需要重点验证的环节。

ML-SHARP 对完整合成画面进行预测后，会产生覆盖整张画面的候选高斯集合。我们不使用这套预测结果直接替换原始场景，而是尝试筛选生成区域及其衔接区域对应的候选高斯。能够输出 PLY 不等于几何正确，也不等于新旧高斯能够正确融合。

不能简单地将两份 PLY 文件拼接。

需要完成：

1. 确定新高斯的坐标系。
2. 根据对应相机位姿进行坐标变换。
3. 确定新高斯与原场景的空间关系。
4. 根据生成区域筛选需要保留的高斯。
5. 保护原始场景中不允许修改的内容。
6. 处理新旧高斯的重叠、遮挡和边缘衔接。
7. 重新渲染并检查融合结果。

需要读取实际 predictor.output_resolution，将生成 Mask 映射到预测网格，并验证映射关系。高斯具有空间尺度，边界高斯可能跨越 Mask，因此需要设计边界及衔接带筛选策略，而不是简单二值裁切。

当前 SHARP predict_image() 使用单位外参，因此预测高斯位于相机局部坐标系。系统必须使用当前视角的 Camera-to-World 位姿，将高斯均值和协方差（旋转、尺度）变换到统一世界坐标系。具体实现需要通过已知点和多视角渲染验证。

## 6. 人工验收与迭代

AI 不是一次性生成整个场景。

每次生成都是一次独立的、可以接受或拒绝的修改。

用户可以：

- 接受生成结果。
- 修改 Prompt。
- 修改可选条件。
- 调整生成区域。
- 重新生成。
- 拒绝结果并恢复之前的场景。
- 移动相机，发现新的缺失区域。

系统需要保存每次修改的版本和对应参数。

不要求数学意义上的全局收敛。

最终完成条件是：用户认可当前场景，并且目标相机序列通过质量验收。

## 7. 项目非目标

本项目暂时不追求：

- 完整 360° 场景重建。
- 任意相机位置下都正确的完整世界模型。
- 重新实现 ML-SHARP。
- 自行训练基础扩散模型。
- 必须使用全部 ControlNet 条件。
- 通过单一数学损失函数自动决定场景是否完成。
- 引入 Blender 作为主要场景创作工具。

## 8. 当前主要技术风险

1. SD 生成内容的透视与深度可能不符合指定相机。
2. ML-SHARP 两次独立预测的深度可能不一致。
3. 新旧高斯的坐标系转换可能存在误差。
4. 新高斯可能重复覆盖原始内容。
5. 单视角生成的物体可能在侧视角出现错误。
6. 多轮补充可能产生边缘接缝和重复结构。
7. SHARP 对生成图片的焦距和相机参数必须明确控制。

这些问题必须通过独立实验验证，不能预先假设已经解决。

## 9. 开发原则

- 先验证最小闭环，再增加复杂能力。
- 优先复用 ML-SHARP。
- 保留原始高斯场景。
- 所有修改可撤销。
- 所有生成任务保留相机参数。
- 所有控制条件可选。
- AI 负责创作，程序负责数据管理和空间约束。
- 人工验收决定是否接受修改。
## 10. SHARP 输入策略、Patch 与焦距约定

### 10.1 Patch 能否直接生成 3DGS？

从接口层面看，SHARP 接收 RGB 图像并预测高斯。Patch 可以作为输入尝试预测，也可以导出 PLY。

但这只说明模型能够运行，不代表 Patch 的几何可信。

裁剪 Patch 缺少周围场景上下文。更重要的是，任意位置的裁剪会改变主点相对于 Patch 图像中心的位置，而当前 SHARP predict_image() 只构造中心主点的内参矩阵。

因此，基础工作流不把裁剪 Patch 单独交给 SHARP。

### 10.2 推荐输入：完整目标视角画面

推荐流程：

1. 使用当前 3DGS 和目标 PerspectiveCamera 渲染完整 RGB 画面。
2. 在完整画面中指定需要补充的区域 Mask。
3. 使用 SD 1.5 对该区域进行 Inpainting。
4. 人工验收生成结果。
5. 将验收后的生成区域合成回完整画面，Mask 外像素恢复为原始渲染结果。
6. 将完整合成画面交给 SHARP，并显式传入目标相机的 f_px。
7. 将 SHARP 输出视为整张画面的候选高斯，而不是直接替换原场景。
8. 将生成 Mask 映射到 SHARP 输出网格，筛选新增区域及衔接区域的候选高斯。
9. 对 Mask 外区域进行基线对比，检查预测是否改变了原有区域的候选几何。

完整画面提供更多上下文，但不能保证生成内容的几何正确，也不能保证 SHARP 在 Mask 外的预测保持不变。

### 10.3 EXIF、FOV 与 f_px

当前 ML-SHARP 上游 io.load_rgb() 的处理逻辑：

1. 优先读取 FocalLengthIn35mmFilm / FocalLenIn35mmFilm。
2. 如果没有，则尝试读取 FocalLength。
3. 如果仍然没有，则使用 30mm 作为回退值。
4. 根据图像分辨率和 35mm 画幅对角线换算为像素焦距。

普通原始照片的 EXIF 在其假设成立时可以提供焦距估计，但 AI 生成图片通常没有可信的相机 EXIF。

本项目应直接从 PerspectiveCamera 计算并传入 f_px。

对于垂直 FOV 为 fov_y、图像高度为 H 的标准居中透视相机：

~~~python
f_px = height / (2 * tan(fov_y / 2))
~~~

当前 SHARP 的 predict_image(predictor, image, f_px, device) 接口可以显式使用这个焦距。

集成时应使用 Python API，而不是依赖 CLI 自动读取生成图片的 EXIF。

### 10.4 相机内参与位姿是两件事

焦距只描述内参，不包含相机在场景中的位置和旋转。

当前 SHARP 内部构造：

- fx = fy = f_px
- cx = width / 2
- cy = height / 2

并使用单位外参将预测反投影到相机局部坐标系。

调用 SHARP 后仍须使用当前 PerspectiveCamera 的 Camera-to-World 位姿，将候选高斯变换到项目世界坐标系。

### 10.5 上游实现参考

- [CLI prediction](https://github.com/apple-aiml-research/ml-sharp/blob/main/src/sharp/cli/predict.py)
- [Image I/O and EXIF focal length](https://github.com/apple-aiml-research/ml-sharp/blob/main/src/sharp/utils/io.py)
- [Gaussian representation and transforms](https://github.com/apple-aiml-research/ml-sharp/blob/main/src/sharp/utils/gaussians.py)

集成时应固定 ML-SHARP 具体 commit/version，并以实际安装版本复核。

# 梵醺儿 · Fan-Xun-er

**Blender 角色工程 · v5.11**　[下载模型](model/v5_11_fingers_B.blend) · [全身大图](preview/B11_Full.png) · [打开工程](#下载与打开)

梵醺儿有一头从粉色渐变至浅粉的长卷发，额前的白色挑染与黑色弯角勾勒出轮廓。黑瞳里的白十字也出现在颈圈、泡泡袖和腰带上，把面部与服装的细节串在一起。

## 全身三视图

| 正面 | 侧面 | 背面 |
| :---: | :---: | :---: |
| ![梵醺儿正面](preview/Fan_Front.png) | ![梵醺儿侧面](preview/Fan_Side.png) | ![梵醺儿背面](preview/Fan_Rear.png) |

三张正交视图采用相同比例。侧面可以看到长卷发与后背之间的空间，以及裙摆前后的高低差。背面能看清发尾的层次和带有浅色斑纹的弧形长尾。

## 服装与配饰

<p align="center">
  <a href="preview/Fan_Outfit.png"><img src="preview/Fan_Outfit.png" width="560" alt="梵醺儿的泡泡袖、收腰短裙与双层荷叶边"></a>
</p>

浅灰色上衣用竖向拼缝和一列深色纽扣收束到腰带。裙身从腰间向外展开，细线沿前片勾边，裙摆以两层错开的荷叶边收尾。

| 领口与银铃 | 腰带与裙摆 |
| :---: | :---: |
| ![高领颈圈、蝴蝶结与银铃](preview/Fan_Ribbon.png) | ![十字腰带、裙身滚边与褶边](preview/Fan_Waist.png) |

黑色蝴蝶结的褶线向中央聚拢，银铃悬在正中。两侧泡泡袖上的白色十字与腰带中央的十字相呼应。

<p align="center">
  <a href="preview/Fan_Boots.png"><img src="preview/Fan_Boots.png" width="520" alt="梵醺儿的长袜、踝带与高跟鞋"></a>
</p>

深色长袜在脚踝处过渡到浅色，窄踝带与高跟鞋形成两道深色轮廓。以上三视图和服装特写均由 v5.11 工程渲染。

## 眼睛与面部

| 左 45° | 正面 | 右 45° |
| :---: | :---: | :---: |
| ![左侧视角](preview/F09_Left45.png) | ![面部正面](preview/F09_Face.png) | ![右侧视角](preview/F09_Right45.png) |

眼球贴合眼眶曲面，眼线、虹膜与高光随眼形一起调整。[侧面特写](preview/F09_Profile.png) 展示了眼球与鼻梁的相对深度。面部图沿用 v5.09 的验收渲染，v5.11 保留了这版脸型与眼睛。

## 下载与打开

直接打开 [Blender 工程文件](model/v5_11_fingers_B.blend)，点击 **Download raw file** 下载约 124 MiB 的模型。三张 4096 × 4096 贴图均已打包，单独下载工程即可打开。已在 Blender 5.3.1 中验证。

也可以安装 [Git LFS](https://git-lfs.com/) 后克隆整个仓库，同时获取所有预览图。

```bash
git lfs install
git clone https://github.com/jiushu-gif/3D_Model_for_Fan-Xun-er.git
cd 3D_Model_for_Fan-Xun-er
git lfs pull
```

如果下载到的 `.blend` 只有几百字节，说明拿到的是 LFS 指针。请在仓库目录运行 `git lfs pull` 获取完整文件。

打开工程后按 **F12** 渲染默认全身镜头 `A06.Portrait 85`。在场景属性中切换活动相机，可用 `A06.Face` 查看正脸，或用 `A06.Left45`、`A06.Right45` 检查眼睑与刘海的遮挡。

## 继续编辑

选中 `Char_Body_Face`，在物体属性的自定义属性中调节 `F01 Roundness`。从 0 调到 1，眼形会逐渐变圆，定稿值为 1。

原始身体 `Char_Body` 保持隐藏，方便回看基础网格。建议另存工作副本，避免同时显示原始身体和工作模型造成表面重叠。

# 梵醺儿

**5.13-I3 · Blender 角色工程**　[下载完整工程（150.1 MiB）](https://github.com/jiushu-gif/3D_Model_for_Fan-Xun-er/raw/refs/heads/main/model/梵醺儿_v5.13-I3.blend)　·　[全身三视图](#全身三视图)　·　[双角与长垂耳](#双角与长垂耳)　·　[服装与配饰](#服装与配饰)　·　[打开工程](#打开工程)

![梵醺儿正面近景，深色右角与灰白左角分列粉色卷发两侧，长垂耳舒展到肩外](preview/Fan_Ears.png)

梵醺儿的右眼里有一枚白十字，与颈圈、泡泡袖和腰带上的十字呼应。左眼的粉色虹膜下方有一道浅色月牙。额前的白色挑染顺着刘海向内收尖，脸颊旁的卷发则在发梢渐变成浅粉白。

**本版更新**　左角改为灰白色并保留环纹，清理了刘海下方的暗痕，平滑了下巴与下颚的过渡。服装补齐了内层面料、包边和缝线，修正了腿部边缘的杂色，并恢复了主体材质在预览模式下的正常显示。下方展示图均由 5.13-I3 工程使用 Cycles 重新渲染。

## 全身三视图

[![梵醺儿的正面、侧面与背面等比例正交视图](preview/Fan_Views.png)](preview/Fan_Views.png)

[三视图合版](preview/Fan_Views.png)　·　[正面](preview/Fan_Front.png)　·　[侧面](preview/Fan_Side.png)　·　[背面](preview/Fan_Rear.png)　·　[85 mm 全身照](preview/Fan_Portrait.png)

三张正交视图使用相同比例。侧面可以看清耳尖、后发和肩线之间的距离。背面能看到卷发的分层，以及斑纹尾巴从深紫灰到浅粉色的过渡。

## 双角与长垂耳

左右以梵醺儿自身为准。正面看，画面左侧是深色右角和带缺口的右耳，画面右侧是灰白左角和带黑色阶梯纹的左耳。

| 右侧 45° · 深色角 | 左侧 45° · 灰白角 |
| :---: | :---: |
| ![梵醺儿右侧，深色角上的浅色环纹与十字眼](preview/Fan_Right45.png) | ![梵醺儿左侧，灰白角的渐变与粉色虹膜](preview/Fan_Left45.png) |
| ![右耳上缘的弧形缺口与浅粉耳缘](preview/Fan_Ear_Right.png) | ![左耳的黑色阶梯纹和浅粉耳缘](preview/Fan_Ear_Left.png) |

[面部与刘海特写](preview/Fan_Head.png)　·　[双耳背面](preview/Fan_Ears_Back.png)　·　[后发与卷发层次](preview/Fan_Hair_Back.png)

## 服装与配饰

![梵醺儿半身，黑色蝴蝶结、银铃、灰色拼接上衣与十字腰带](preview/Fan_Half.png)

蝴蝶结贴在领口下方，结心的小扣穿过银铃挂环。从侧面可以看到挂环与衣服前片垂直。门襟两侧的弧形拼缝向腰间收拢，浅色滚边沿裙子前片延伸，在双层荷叶边上方勾出一道弧线。

| 领口与银铃 | 泡泡袖与上衣侧缝 |
| :---: | :---: |
| ![十字颈圈、蝴蝶结与银铃连接处](preview/Fan_Ribbon.png) | ![上衣侧面、泡泡袖与银铃的悬挂角度](preview/Fan_Profile.png) |
| **门襟与拼色** | **腰带与裙摆** |
| ![灰色拼接上衣的弧形分割线和四颗纽扣](preview/Fan_Chest.png) | ![腰带中央的十字、裙身滚边和双层荷叶边](preview/Fan_Waist.png) |

[服装全貌](preview/Fan_Outfit.png)　·　[长袜、踝带与高跟鞋](preview/Fan_Boots.png)

## 打开工程

1. 下载 [梵醺儿_v5.13-I3.blend](model/梵醺儿_v5.13-I3.blend)。在 GitHub 文件页选择 **Download raw file**。完整文件为 **157,371,026 字节**。
2. 用 **Blender 5.3.1** 打开。工程已打包三张 4096 × 4096 贴图和两张 512 × 512 织纹贴图，无需另行配置贴图目录。
3. 按 **F12** 可用默认相机 `A06.Portrait 85` 渲染从头部到裙摆的人像。若要拍摄完整正面全身照，请切换到 `A06.Front`，把输出尺寸设为 960 × 1600。浏览材质时可启用场景灯光和场景世界，减少视口与渲染之间的光照差异。

这是静态角色工程，尚未绑定骨骼。当前姿势下已检查服装、身体、裙摆与尾巴的间距。若后续绑定或改变姿势，请重新检查遮挡与穿插。

<details>
<summary>相机与展示图设置</summary>

85 mm 全身照使用临时相机，位置为 `(-0.397, -3.164, 0.691)`，朝向 `(-0.001, -0.022, 0.593)`，输出尺寸为 1024 × 1536。工程保留原有默认机位。

| 视角 | 工程内相机 | 输出尺寸 | 参数 |
| --- | --- | --- | --- |
| 全身正面、侧面、背面 | `A06.Front`、`C12.Side`、`A06.Rear` | 960 × 1600 | 正交比例 1.293 |
| 半身 | `C12.Half` | 1248 × 1300 | 正交比例 0.595 |
| 双耳正面 | `A12.Front` | 1536 × 960 | 正交比例 0.507，Z = 1.032 |
| 面部正面 | `A06.Face` | 1280 × 1152 | 134 mm，Z = 1.055 |
| 角色右侧、左侧 45° | `A06.Left45`、`A06.Right45` | 1080 × 972 | 131 mm，Z = 1.053 |
| 后发近景 | `A12.Back` | 1120 × 1200 | 正交比例 0.309，Z = 1.032 |

</details>

<details>
<summary>继续编辑模型</summary>

- **主体与脸型**　使用 `Char_Body_Face`。形态键 `H13 | Jaw contour` 控制下颚修正，自定义属性 `F01 Roundness` 控制眼形。原始身体 `Char_Body` 保持隐藏，避免两套网格重叠。
- **发型**　集合 `Hair_Refinement_5.13` 和 `Hair_Refinement_5.13-C` 分别存放刘海与脸颊卷发。形态键 `13D | Rear curl crease` 控制后发局部折痕修正。
- **长垂耳**　右耳为 `Part_Ear.R`，左耳为 `Part_Ear.L`。

</details>

<details>
<summary>用 Git LFS 克隆与校验</summary>

安装 [Git LFS](https://git-lfs.com/) 后执行以下命令。如果本地的 `.blend` 文件只有几百字节，请在仓库目录运行 `git lfs pull` 下载完整文件。

```bash
git lfs install
git clone https://github.com/jiushu-gif/3D_Model_for_Fan-Xun-er.git
cd 3D_Model_for_Fan-Xun-er
git lfs pull
```

5.13-I3 工程的 SHA-256 校验值为 `f08c9f42384866e9decb3f121b6d4bdec9498f8fc79a019ce51f75ac33b6a0a5`。

</details>

[上一版 · 梵醺儿 5.13-D](https://github.com/jiushu-gif/3D_Model_for_Fan-Xun-er/tree/15787f313078a464078533f16ec8a39365da5cfe)　·　[梵醺儿 5.12-E](https://github.com/jiushu-gif/3D_Model_for_Fan-Xun-er/tree/ae0a25c6c5051acdbc2633a1cb532378f3e4ad5b)

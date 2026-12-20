# RedShift-5D Assets · 红移 5D 模型库

> **EA has not endorsed and does not support this product.**<br>
> This project is not endorsed by or affiliated with EA or its licensors.<br>
> 本项目由社区独立维护，与 EA 及其授权方无隶属关系。EA 未认可或支持本项目。

本库为红移 5D（RedShift-5D）制作和整理，供《红色警戒 2：尤里的复仇》社区进行非商业 MOD 开发参考与技术交流。 原游戏及第三方素材的权利归各自权利人所有。复用前请核对单项许可。[使用条款与侵权反馈](LICENSE.md#zh)

This unofficial collection was created and curated for RedShift-5D as a reference for noncommercial mod development and technical exchange in the Red Alert 2: Yuri’s Revenge community. Game and third-party assets remain subject to their respective rights and licenses. [Terms and rights reports](LICENSE.md#en)

[中文](#zh) · [English](#en) · [游戏 / Game](https://github.com/xcjk-tofuture/RedShift-5D) · [模型索引 / Viewer](index.html) · [清单 / CSV](index.csv) · [署名与使用条款 / Terms](LICENSE.md)

<p align="center">
  <a href="showcase-base.webp"><img src="showcase-base.webp" alt="盟军基地与地形 / Allied base and terrain" width="49%"></a>
  <a href="showcase-infantry.webp"><img src="showcase-infantry.webp" alt="步兵与装备 / Infantry and equipment" width="49%"></a>
</p>

<p align="center">点击放大 · 压缩预览，精度以原模型为准<br>Click to enlarge · Compressed previews. Open the source models for full detail.</p>

<a id="zh"></a>
## 为红移 5D 制作与整理

[红移 5D](https://github.com/xcjk-tofuture/RedShift-5D) 让指挥官负责基地运营，队友可以在同一场战斗里切进第一人称。这里收录的是战场中的静态模型。人物动作、第一人称装备、载具和原版游戏文件单独管理。

| 分类 / Category | 模型组 / Groups | 文件 / Files |
| --- | ---: | ---: |
| 建筑及部件 / Buildings and parts | 310 | 444 |
| 树木 / Trees | 36 | 64 |
| 矿物 / Minerals | 34 | 772 |
| 人物 / Characters | 50 | 52 |
| 合计 / Total | 430 | 1,332 |

### 浏览与使用

1. 解压仓库，用新版浏览器打开 **index.html**。网页在本地运行，GitHub 文件页仅显示源码。
2. 输入「奴隶」或 `SLAV`，点开卡片，拖动旋转、滚轮缩放。切换文件可查看同组的其他形态、部件或雪地版本。在页面底部点击页码，或输入页码按回车直达。
3. **网页为压缩预览，实际精度以打开原模型文件为准。** 人物预览最长边上限为 192 格，其他模型为 128 格。更小的原生网格保留原尺寸。单部件 VXL 显示文件网格，多部件 VXL 显示静态包围盒并可展开各部件网格，GLB 显示原始坐标系的包围盒。三轴依次为 X、Y、Z。
4. 复用前先查看[使用与署名条款](LICENSE.md)。详情页可复制署名、文件路径和 SHA-256。欢迎在作品说明中附上游戏主页。

### 模型与游戏的对应关系

人物取自 1.0.0 完整资源包中游戏优先使用的准备或待机姿势。美国大兵和重装大兵另保留部署形态。网页按同一份文件生成预览，详情列出游戏来源。SEAL 与 GHOST 共用海豹突击队模型，CTECH 与 CIV3 共用同一外观。可用原编号搜索。

- 奴隶、恐怖分子、尤里复制人、尤里 X 等 10 个 CAST255 角色将准备姿势的部件变换写入静态 VXL。未收录动作序列或 HVA。各阵营工程师共用 `YENGINEER`。
- 纽约世贸中心统一使用单塔。`CANWY05` 适配 4×4，`CANEWY05` 适配 2×2，两种占地均有进驻外观。覆盖旧包时请先移除旧文件 `assets_3d/CANEWY05.glb`，避免它优先加载。
- `TREE01` 至 `TREE36` 按原版地形 ID 索引。有雪地模型时使用对应的 `_SNO` 文件。矿物根据品种、储量和地形分组。
- 静态库只能补充游戏资源。使用完整动画包的玩家请保留原来的资源路径，避免覆盖动作与校准文件。

<a id="en"></a>
## Created and curated for RedShift-5D

[RedShift-5D](https://github.com/xcjk-tofuture/RedShift-5D) lets one player manage the base while teammates take direct control of units in the same battle. This collection contains static world models. Animations, first-person gear, vehicles and original game files are managed separately.

### Browse and use

1. Download and extract the repository. Open **index.html** in a current browser and choose **English**. The viewer runs offline. GitHub only displays the source.
2. Search for a name such as “Slave” or the ID `SLAV`. Open a card, drag to rotate and scroll to zoom. Choose a file to switch parts, states or terrain variants. Click a page number in the footer or type one and press Enter.
3. **Previews are compressed. Open the source model to judge full detail.** The longest preview axis is capped at 192 voxels for characters and 128 for other models. Smaller native grids retain their resolution. Dimensions are X × Y × Z. Single-part VXLs show their grid. Multipart VXLs show assembled bounds and expandable per-part grids. GLBs show bounds in original model units.
4. Read the [usage and attribution terms](LICENSE.md) before reuse. Copy a credit line, file path or SHA-256 from the detail panel. Links to the game are appreciated.

### Matching the game

Characters use the ready or idle pose selected by the 1.0.0 full pack. G.I. and Guardian G.I. also have deployed variants. Previews come from the same files as downloads. Each detail panel shows the runtime source. SEAL shares GHOST and CTECH shares CIV3. Search either ID to find the model.

- Ten CAST255 characters, including Slave, Terrorist, Yuri Clone and Yuri Prime, store their ready-pose transforms in static VXL files. No animation sequences or HVA files are included. All engineers use `YENGINEER`.
- New York uses one tower per placement. `CANWY05` covers 4×4 cells and `CANEWY05` covers 2×2. Both include garrison overlays. Remove the legacy `assets_3d/CANEWY05.glb` before updating an older installation because GLB takes precedence.
- Trees follow the original terrain IDs from `TREE01` through `TREE36`. Snow variants carry the `_SNO` suffix. Mineral variants represent different types, growth levels and terrain.
- Keep the existing asset path if you have the full animation pack. This static collection alone cannot supply animations or calibrations.

## 路径配置 / Example configuration

将路径指向包含两个资源子目录的根目录。 / Point to the parent of both asset folders.

```toml
[paths]
assets_3d_dir = "D:/Games/RedShift-5D-Assets"
```

[磁暴线圈 / Tesla Coil](assets_3d/TESLA_SOURCE.md) · [磁能反应炉 / Tesla Reactor](assets_3d/NAPOWR_SOURCE.md)

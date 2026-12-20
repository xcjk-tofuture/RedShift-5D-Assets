# VERA20K 苏军磁能反应炉试装补丁

将 assets_3d 文件夹放在 VERA20K 的可执行文件旁。这个构建的 F3 模式读取 NAPOWR.vxl。NAPOWR.glb 是内嵌贴图的静态网格。游戏进程已缓存过旧版时，退出后重开，再进入 F3。

## 来源与修改

**Red Alert 2 Russia Power Plant** by **TraianDumbrava**。作者页与下载归档均标为 Creative Commons Attribution。源 GLB 来自 Allen Institute for AI 的 Objaverse 1.0 公开归档。[作者模型页](https://sketchfab.com/3d-models/red-alert-2-russia-power-plant-8215323a171d49a38d1b11f61f60333d) · [Objaverse 下载说明](https://objaverse.allenai.org/docs/objaverse-1.0/)

移除了源模型中的投影阴影面。中央球体、两侧装置与底部结构沿用源网格。模型等比缩放到 3×2 占地内，Y 轴朝上，底部贴地。两张 BaseColor 下采样到 128 像素，以点采样方式打包进 GLB，适度提亮暗部。交付模型是静态主体。

| 项目 | 结果 |
| --- | --- |
| GLB 三角面 | 4,836 |
| 网格包围盒，宽×高×深 | 3.00×1.29×1.28 格 |
| VXL 网格 | 48×21×21 |
| 阵营色索引 | 222 个红色装饰体素参与重映射 |
| VXL 可见面折算 | 12,268 个三角面 |
| 同比例、底边居中的轮廓对照 | 旧版约 59%，本版约 82% |

轮廓数据来自离线渲染。以原版 NGPOWR.SHP 的健康建成帧为参照。保留中央实体球体，不把 NGPOWR_A 的电弧烘进静态资产。

## English attribution and historical build notes

**Red Alert 2 Russia Power Plant** by **TraianDumbrava**. The [artist's page](https://sketchfab.com/3d-models/red-alert-2-russia-power-plant-8215323a171d49a38d1b11f61f60333d) and archive list Creative Commons Attribution. The source GLB came from [Objaverse 1.0](https://objaverse.allenai.org/docs/objaverse-1.0/).

The original VERA20K prototype loaded NAPOWR.vxl from assets_3d after restart. A static GLB contained embedded textures. The conversion removed the shadow plane, preserved the sphere, side assemblies and base, aligned the bottom to the ground with Y up, and fitted the object proportionally into a 3 × 2 footprint. Two base-color maps were reduced to 128 pixels with nearest sampling and slightly brighter shadows.

Historical measurements include 4,836 triangles, a 3.00 × 1.29 × 1.28 cell bounding box, a 48 × 21 × 21 voxel grid, 222 team-color voxels and 12,268 equivalent visible triangles. The bottom-aligned silhouette overlap with the completed, undamaged NGPOWR.SHP frame went from roughly 59% to 82%. The sphere is solid and NGPOWR_A arcs are excluded. These measurements describe the prototype. Check the index for the current file.

# wang-obj

[English](README.md) | 简体中文

纯 Wang 实现的 Wavefront OBJ 几何加载器，面向编辑器、导入器和运行时网格工具。

- 解析 `v`、`vt`、`vn` 和 `f`；正负（相对）索引解析为从零开始的索引。
- 面保存每个角的 `V`、`Vt`、`Vn` 列表（省略时为 `-1`），并用扇形三角化转换为三角形（`TriangulateIndices`、`TriangleCount`）。
- 计算轴对齐包围盒（`BoundsMin`、`BoundsMax`）；空模型安全返回零值。
- 忽略 `o`、`g`、`s`、`mtllib`、`usemtl`；跳过注释和多余空白。

限制：不解析 MTL 材质、平滑组法线、切线或二进制 `.obj` 变体；扇形三角化面向渲染时假设多边形为凸。

Canonical Pascal entry `src/Obj.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 4/4 each. Prior source pins/receipts historical.

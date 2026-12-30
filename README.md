# wang-obj

English | [简体中文](README-CN.md)

Wavefront OBJ geometry loader in pure Wang for editors, importers and runtime mesh tools.

- Parses `v`, `vt`, `vn` and `f`; positive and negative (relative) indices are resolved to zero-based values.
- Stores faces with per-corner `V`, `Vt`, `Vn` lists (`-1` when omitted) and converts to triangles with fan triangulation (`TriangulateIndices`, `TriangleCount`).
- Computes axis-aligned bounds (`BoundsMin`, `BoundsMax`) and safely returns zeros for empty models.
- Ignores `o`, `g`, `s`, `mtllib`, `usemtl`; comments and extra whitespace are skipped.

Limits: no MTL material parsing, no smoothing-group normals, no tangents or binary `.obj` variants; fan triangulation assumes convex polygons for rendering.

Canonical Pascal entry `src/Obj.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 4/4 each. Prior source pins/receipts historical.

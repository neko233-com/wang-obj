---
name: wang-obj
description: "Load Wavefront OBJ geometry and triangulate convex polygon faces for Wang importers."
---

<!-- wang-library-agent-skill:v1 -->
# wang-obj

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-obj`, manifest version `0.1.0`, entry `src/Obj.wang`.
- Source revision: `b21d8098d67e9a75b3c3095d70c05c7168e9deb6` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Obj.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Obj = { git = "https://github.com/neko233-com/wang-obj", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Obj;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `TriangulateIndices`, `TriangleCount`, `BoundsMin`, `BoundsMax`

- Resolve face corner index lists and missing -1 attributes, triangulate only suitable polygons and inspect bounds.

## Boundaries

- No MTL, smoothing normals, tangents or binary OBJ; fan triangulation assumes convex polygons.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Obj.test.wang`.
- Example from repo root: `wang test tests/Obj.test.wang --strict -j 1` and `wang test tests/Obj.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Canonical Pascal entry `src/Obj.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 4/4 each. Prior source pins/receipts historical.

Check `Model.Ok/Error` before using geometry; no forward indexes in supported subset, invalid/missing position or malformed optional attribute rejects, no partial triangles. Current strict19f VM/native5/5.

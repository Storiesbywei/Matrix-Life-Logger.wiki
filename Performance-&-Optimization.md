# Performance & Optimization

| Area | Guideline |
|------|-----------|
| Frame-rate | Target ≥ 90 FPS; drop particle count if FPS < 60 |
| LOD | Swap low-poly meshes > 5 m away |
| Culling | Frustum + distance-based entity pooling |
| Thermal | Monitor `ProcessInfo.thermalState`; disable shadows if high |
| Memory | Entity pool + reuse; purge off-screen anchors |

Profiling hooks: `RealityKit.DebugOptions.showStatistics`.  [oai_citation:10‡matrix-life-logger-claude-md.md](file-service://file-F8MyAEL2BCYjz9pwFGn1Fm)
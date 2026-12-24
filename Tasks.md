---
tags:
  - Work
---
- [ ] `std::visit` 和 `std::variant`
- [ ] `GsMapboxGL::setGlobalState` 了解maplibre native

## GEOS 在 ecdis-sdk-2使用

| 文件                                                              | 典型用途                                                      |
| --------------------------------------------------------------- | --------------------------------------------------------- |
| `GsGeometry.cpp`                                                | `GsGeometryToGEOS` / `GsGeometryFromGEOS` 双向转换            |
| `GsCoordSequence.cpp`                                           | `GEOSCoordSequence`、`ToGEOS`                              |
| `GsNode.cpp`、`GsEdge.cpp`                                       | 点/线转 GEOS                                                 |
| `GsPolygon.cpp`                                                 | 面与洞转 GEOS（另含 C++ 异常头）                                     |
| `GsMultiPoint.cpp`、`GsMultiEdge.cpp`、`GsMultiPolygon.cpp`       | 组合几何 `GEOSGeom_createCollection_r`                        |
| `GsBaseFeature.cpp`                                             | `GEOSPrepare_r`、`GEOSPreparedContains_r` / `Intersects_r` |
| `GsCore.cpp`                                                    | 上下文 `GEOS_init_r` / `finish_r`，union/difference/within 等  |
| `GsTileBuilder.cpp`、`GsTileBuilderMB.cpp`、`GsTileBuilderH5.cpp` | Clipper 与 GEOS 折线互转                                       |
| `GsCollision.cpp`                                               | 除 C++ API 外，部分路径仍用 `GEOS_*_r`（经 `core->hGEOSContext`）     |

- `Include/impl_GsGeometry.h`：`__GsGeometryToGEOS__`、`GEOSGeometry *`
- `Include/impl_GsBaseFeature.h`：`GEOSPreparedGeometry *pg`、`GEOSGeometry *g`

| 文件                                               | 说明                                                               |
| ------------------------------------------------ | ---------------------------------------------------------------- |
| `GsCollision.cpp` + `Include/impl_GsCollision.h` | `GeometryFactory`、`RectangleIntersection`、buffer、polygon 裁剪等（主体） |
| `GsLeglin.cpp`                                   | 航线/线要素 buffer（`BufferOp`）                                        |

- **GEOS C API（[`geos_c.h`](rhs:rhs:files-tab/file?{"path":"E:\\ECDIS\\NaviLib\\include\\s57\\geos_c.h","sessionId":"1e1587cc-a770-4ebe-ac9f-c521927199d4"})）**：几何模型（`GsGeometry` 及子类）、`GsCore` 上下文、`GsBaseFeature` 空间谓词、三套 `GsTileBuilder*` 的 Clipper↔GEOS 辅助函数。
- **GEOS C++ API**：集中在 **碰撞检测**（`GsCollision`）和 **Leglin buffer**（`GsLeglin`），`GsPolygon.cpp` 仅额外引入 `GEOSException` 头。

## 碰撞检测

GEOS C++ API, Geodesic
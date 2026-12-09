---
tags:
  - GIS
  - SQLite
---
docs(MapBox): https://docs.mapbox.com/help/glossary/mbtiles/
github: https://github.com/mapbox/mbtiles-spec/blob/master/1.3/spec.md
gdal: https://gdal.org/en/stable/drivers/raster/mbtiles.html
reference: http://www.bigemap.com/helps/doc2018011785.html

## 为什么使用 SQLite 存储瓦片

MBTiles利用SQLite数据库来存储，`.mbtiles` 就是 `.sqlite`，mbtiles提供了规范，使得数以百万的瓦片数据存储在一个文件中。

>[!important]
SQLite数据库支持多种平台。每个`.sqlite` 文件是一个独立的数据库， 复制到别的地方之后它的行、表和索引都可以直接用，不需要外部权限系统，数据库后台进程和配置

## 在 SQLite 使用瓦片坐标

MBTiles 数据库里有 `metadata` 和 `tiles` 两张表，通过 `tiles` 表可以查到这些瓦片。对于一个瓦片，WEB 地图常用的瓦片 URL 路径格式是 `z/x/y` 的坐标形式，在磁盘通常存储在以z、x为名字上的目录中,这样一个瓦片文件路径是 `z/x/y.png`。

`tiles` 表中的 `zoom_level`、`tile_column` 和 `tile_row` 三个列，分别对应 `z/x/y`
- `z`：缩放级别（Zoom），通常从 `0` 开始（全球 1 张瓦片），每增加一级瓦片数量按 $4^{z}$ 增长
- `x`：横向列号，标准 XYZ 模式下一般从左往右递增
- `y`：纵向行号，标准 XYZ 模式下通常从上往下递增（左上角为起点）

>[!attention]
>MBTiles 数据库中的 `tile_row` 使用 TMS 行号体系，而很多地图渲染引擎使用 XYZ 行号体系

查询在这张地图中级别为8时有多少张瓦片：

```sql
SELECT tile_data FROM tiles WHERE zoom_level = 8 AND tile_column = 116 AND tile_row = 192;

SELECT COUNT(*) FROM tiles WHERE zoom_level = 8;
```

使用 python 像查询数据库一样查询 mbtiles，sqlite3 有针对不同语言的 API

```py
import sqlite3

def read_tile(path, z, x, y):
    """
    @brief Reads tile data from an MBTiles database.
    
    Retrieves the binary data (tile_data) of a specified tile from the
    SQLite database using its zoom level and tile coordinates.
    
    @param path Path to the MBTiles database file.
    @param z Zoom level of the tile.
    @param x Tile column index (X coordinate).
    @param y Tile row index (Y coordinate, using the TMS scheme).
    
    @return Tile data as bytes if the tile exists; otherwise, None.
    """
    if not path:
        return None
    for _ in (0, 1):
        try:
            row = connection(path).execute(
                'SELECT tile_data FROM tiles WHERE zoom_level=? AND tile_column=? AND tile_row=?',
                (z, x, y)).fetchone()
            return None if row is None else row[0]
        except sqlite3.Error:
            drop_connection(path)
    return None
```

Reference: http://cntchen.github.io/2016/05/09/%E5%9B%BD%E5%86%85%E4%B8%BB%E8%A6%81%E5%9C%B0%E5%9B%BE%E7%93%A6%E7%89%87%E5%9D%90%E6%A0%87%E7%B3%BB%E5%AE%9A%E4%B9%89%E5%8F%8A%E8%AE%A1%E7%AE%97%E5%8E%9F%E7%90%86/

`tiles` 表的 `tile_data` 字段虽然是 SQLite 的 `BLOB` 类型，但它实际上存储的是**经过编码（可能经过压缩）的地图瓦片二进制数据**。具体存储什么，取决于是栅格瓦片还是矢量瓦片。
- 栅格瓦片：查询得到的 `BLOB` 就是 `PNG` 图片文件的完整二进制内容
- 矢量瓦片：`BLOB` 存储Mapbox Vector Tile (MVT)，是经过 Protocol Buffers（protobuf）编码的矢量要素数据，包含了图层 / 地理要素 / 点线面几何等内容，经常采用 gzip 压缩后存储。

矢量瓦片的解析分为三个步骤，先从 SQLite 读取 BLOB，然后解压 GZIP 数据，最后通过 MVT / Protobuf 解压矢量瓦片

| 文件头                   | 格式        |
| --------------------- | --------- |
| `89504E470D0A1A0A`    | PNG       |
| `FFD8FF`              | JPEG      |
| `52494646...57454250` | WebP      |
| `1F8B`                | GZIP 压缩数据 |

docs(MVT): https://github.com/mapbox/vector-tile-spec?utm_source=chatgpt.com

MBTiles 的数据库结构

```mermaid
flowchart TD
    A["MBTiles SQLite Database"]
    A --> B["metadata"]
    A --> C["tiles"]
    C --> D["zoom_level"]
    C --> E["tile_column"]
    C --> F["tile_row"]
    C --> G["tile_data BLOB"]
    D --> H["瓦片坐标索引"]
    E --> H
    F --> H
    G --> I["瓦片二进制数据"]
```

```mermaid
erDiagram
    metadata {
        TEXT name
        TEXT value
    }
    tiles {
        INTEGER zoom_level
        INTEGER tile_column
        INTEGER tile_row
        BLOB tile_data
    }
    metadata ||--o{ tiles : "describe tiles"
```

## MBTiles 存储效率

地图覆盖大面积的纯蓝色像海洋或空的土地，造成成千上万的重复、冗余的瓦片数据，例如 `4/2/8` 的瓦片在太平洋中间可能看起来就是一张蓝色图片。以及16级可能存在数以百万计的蓝色图片，他们都完全一样。


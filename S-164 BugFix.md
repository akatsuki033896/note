---
tags:
  - Work
  - Bug
---

- [ ] 2.1.2-S101的FC为1.9.0版本的时候还能装2.0.0的海图
ECDIS没有这种校验功能。ECDIS本身不支持2.1.3的导入多个FC/PC，是否要支持FC/PC的校验(SSE=133)这种功能？

- [ ] 2.2.1-本船位置设置里改了没有应用到海图上，方位改不了

- [x] 2.2.2-海图的更新日期和发行日期一直都是一样的，如果更新日期是空的按照文档应该让他为N/A

| 界面列             | 库字段         | **推荐取值规则**（与 S-164 2.2.2 / AdditionalCell 一致）                                                                                            |
| --------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **发行日期 (ISDT)** | `DSID_ISDT` | **数据集通用信息 `DSRD`**（`yyyyMMdd` → 界面 `yyyy-MM-dd`）。本样例 = **2022-04-22**。                                                                   |
| **更新日期 (UADT)** | `DSID_UADT` | **仅当已应用更新时**才有意义：`UPDN > 0` 时取**本次/最后一次成功应用的更新包**的参考日（通常为该更新数据集的 `DSRD`，或与 S-57 类似用更新元数据）；**`UPDN == 0`（新数据集 / base）→ 库内存空，界面显示 `N/A`**。 |

**为何和 CATALOG 不一致？**  

S-164 要求 System Database 的 **ISDT = 数据集 DSRD（2022-04-22）**，不是 CATALOG 的 `issueDate（2026-11-11）`。当前两列都是 2022-04-22，是因为 **UADT 被错误写成 DSRD**

## S-57和S-101怎么写入数据库？

S-57：`SaveSencFromS57DataSource` → `GsS57DataSourceLoadChart`，**整张图的 DSID（含 ISDT/UADT）都从合并后的 dataSource 读**
S-101：几何用 `s101cell`/`BuildFRID`，DSID 原先用 `BuildDSID` 只盯 `m_curGeneralInfo`（通常是**最后解析的那份**文件的 DSRD），**没用**合并结果

在 S-101 里在 `BuildDSID` 之后再调 `ApplyDsidCatalogFromDataSource`，是用 `GsS57DataSourceReadDSID` **补齐**「目录日期应跟合并后的 ISO8211 一致」这一块，和 S-57 对齐
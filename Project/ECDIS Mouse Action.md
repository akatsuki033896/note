---
tags:
  - Work
  - Refactor
---
## Files

- `xnMouseEvent.h/.cpp`：封装鼠标事件——按下/释放/拖拽/双击/滚轮/进离窗口，及修饰键（Shift/Ctrl/Alt）、坐标、滚轮增量。
- `xnMouseAction`：状态分发器，`PerformMouseAction` 按画布当前 `xnMouseStatus` 把事件路由到各 OnXxx 分支，实现浏览、绘制、编辑等交互逻辑。
- `xnMouseStatus.h`：状态枚举，每个状态对应一个光标（新增状态须同步添加 cursor，顺序一一对应）

## Mouse Status

| 状态                                            | 说明（头文件注释）          | Push（压栈）                                                                                                                                       | Pop / 结束                                                                                                                                                                | 读状态 / 其它关联                                                                   |
| --------------------------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `xnMOUSE_VIEW`                                | 正常浏览               | 无窗口 Push；`xnCanvas` 空栈/Clear/Pop 后补入                                                                                                           | —                                                                                                                                                                       | `xnToolBarWidget`、`xnMouseAction` 等作默认态判断                                    |
| `xnMOUSE_NORMAL`                              | （无注释）              | 无                                                                                                                                              | 无                                                                                                                                                                       | 遗留枚举，仓库内无引用                                                                  |
| `xnMOUSE_ZOOM_PART`                           | 局部放大               | 无                                                                                                                                              | 无                                                                                                                                                                       | 遗留枚举，仓库内无引用                                                                  |
| `xnMOUSE_VRMEBL_FIXED`                        | EBL/VRM，本船中心       | `xnToolBarWidget`                                                                                                                              | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`（`MouseStatusChanged`）                                     |
| `xnMOUSE_VRMEBL_FREE`                         | EBL/VRM，任意点        | `xnToolBarWidget`                                                                                                                              | `xnMouseAction`                                                                                                                                                         | 同上                                                                           |
| `xnMOUSE_VRMEBL_FIXED_EDIT`                   | 编辑 EBL/VRM（本船中心）   | `xnVRMEBLPanel`                                                                                                                                | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`                                                           |
| `xnMOUSE_VRMEBL_FREE_EDIT`                    | 编辑 EBL/VRM（任意点）    | `xnVRMEBLPanel`                                                                                                                                | `xnMouseAction`                                                                                                                                                         | 同上                                                                           |
| `xnMOUSE_QUICK_MEASURE`                       | 快速测量               | `xnToolBarWidget`                                                                                                                              | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`                                                           |
| `xnMOUSE_ROUTE_DESIGN`                        | 航线设计               | `xnVoyagePlannerWidget`                                                                                                                        | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`；`xnVoyagePlannerWidget` 读状态校验                             |
| `xnMOUSE_ROUTE_EDIT`                          | 航线编辑航点             | `xnVoyagePlannerWidget`                                                                                                                        | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`                                                           |
| `xnMOUSE_ROUTE_DELETE_WP`                     | 航线删除航点             | `xnVoyagePlannerWidget`                                                                                                                        | `xnMouseAction`                                                                                                                                                         | —                                                                            |
| `xnMOUSE_OBJ_QUERY`                           | 物标查询               | 无                                                                                                                                              | 无                                                                                                                                                                       | 仅 `xnCanvas::PerformMouseAction` 空 `case`；物标查询走 `xnObjectQueryWidget` 弹窗，未压栈 |
| `xnMOUSE_UNVALID`                             | 海图边缘无效             | 无                                                                                                                                              | 无                                                                                                                                                                       | 遗留枚举，仓库内无引用                                                                  |
| `xnMOUSE_GOTO_UP` … `xnMOUSE_GOTO_RIGHT_DOWN` | 边缘跳转（8 向）          | 无                                                                                                                                              | 无                                                                                                                                                                       | 遗留枚举（注释要求与光标数组顺序对应），仓库内无引用                                                   |
| `xnMOUSE_MOVE_SHIP`                           | 移动本船               | `xnToolBarWidget`（`XN_ENABLE_SHIFT_OWN_SHIP`）                                                                                                  | `xnMouseAction`                                                                                                                                                         | —                                                                            |
| `xnMOUSE_LOP`                                 | LOP 定位             | `xnLOPPanel`（面板显示时）                                                                                                                            | `xnLOPPanel`（`hideEvent`）                                                                                                                                               | `xnToolBarWidget` 工具栏逻辑中对 LOP 特殊放行                                           |
| `xnMOUSE_SELECT_LOP`                          | 选择 LOP 线           | `xnLOPPanel`（>3 条线选手动选线）                                                                                                                       | `xnLOPPanel`                                                                                                                                                            | `xnMouseAction` 分发                                                           |
| `xnMOUSE_MANUAL_ADD`                          | 手动更新-添加            | `xnManualUpdatesWidget`                                                                                                                        | `xnMouseAction`；`EndManualUpdates()`                                                                                                                                    | 本窗 `OperateBtnEnable`；`xnLayerQueryWidget` / `xnObjectQueryWidget` 读状态禁操作    |
| `xnMOUSE_MANUAL_MOVE`                         | 手动更新-移动            | `xnManualUpdatesWidget`（含列表双击路径）                                                                                                               | `xnMouseAction`；`EndManualUpdates()`                                                                                                                                    | 同上                                                                           |
| `xnMOUSE_MANUAL_DELETE`                       | 手动更新-删除            | `xnManualUpdatesWidget`                                                                                                                        | `xnMouseAction`；`EndManualUpdates()`                                                                                                                                    | 同上                                                                           |
| `xnMOUSE_MANUAL_MODIFY`                       | 手动更新-修正            | `xnManualUpdatesWidget`                                                                                                                        | `xnMouseAction`；`EndManualUpdates()`                                                                                                                                    | 同上                                                                           |
| `xnMOUSE_MARNOTE_ADD`                         | 添加船员备注             | `xnMarinersNoteWidget`                                                                                                                         | `xnMouseAction`                                                                                                                                                         | —                                                                            |
| `xnMOUSE_MARFEA_ADDPOINT`                     | 船员物标-点             | `xnMarinersFeatureWidget`                                                                                                                      | `xnMouseAction`                                                                                                                                                         | `xnChartActionBar`                                                           |
| `xnMOUSE_MARFEA_ADDLINE`                      | 船员物标-线             | `xnMarinersFeatureWidget`                                                                                                                      | `xnMouseAction`                                                                                                                                                         | 同上                                                                           |
| `xnMOUSE_MARFEA_ADDAREA`                      | 船员物标-区域            | `xnMarinersFeatureWidget`                                                                                                                      | `xnMouseAction`                                                                                                                                                         | 同上                                                                           |
| `xnMOUSE_MARFEA_ADDCIRCLE`                    | 船员物标-圆             | `xnMarinersFeatureWidget`                                                                                                                      | `xnMouseAction`                                                                                                                                                         | 同上                                                                           |
| `xnMOUSE_CHART_PICK`                          | 海图拾取（水深/水位预览/表层流等） | `xnWaterDepthWidget`  <br>`xnWaterLevelPreviewWidget`（`SigRequestChartPick`）  <br>`xnToolBarWidget::StartWaterLevelPick`（当前仓库内无其它调用方，属工具栏 API） | `xnWaterDepthWidget::ExitPickMode`  <br>`xnWaterLevelPreviewWidget`（`SigExitChartPick`）  <br>`xnToolBarWidget::StopWaterLevelPick`  <br>`xnMouseAction`（左/右键拾取结束也会 Pop） | 多窗共用同一状态值；`GetPickTarget` 决定回调投递对象（重构文档已说明）                                  |
| `xnMOUSE_CONTROL_POINT_PICK`                  | 拾取控制点（UKC）         | `xnUKCCalculateWidget::EnableCPPicked`                                                                                                         | `xnUKCCalculateWidget::CleanCPPicked`                                                                                                                                   | `xnMouseAction`（持久拾取，右键/离画布默认不退出）                                            |

### 存储方式

`std::vector<xnMouseStatusEntry> m_mouseStatus` 按栈使用（栈底 → 栈顶）。条目为三字段数据类（`Action/xnMouseStatus.h`）：

| 字段           | 含义                                                                       |
| ------------ | ------------------------------------------------------------------------ |
| `status`     | `xnMouseStatus`（`int`）                                                   |
| `owner`      | 压栈窗口指针（借用）；兼容层 `PushMouseStatus(int)` 等价 `owner == nullptr`              |
| `stackFlags` | 栈顶手势契约（`int` 位标志）；为 `0` 时 Push 自动填入 `xnMouseStatusStackFlagsFor(status)` |
|              |                                                                          |

策略集中在 `Action/xnMouseStatus.cpp`：`makeXnMouseStatusEntry(status, owner)` 构造条目；`LOP` / `CHART_PICK` 带 `RightUpRetain`；`CONTROL_POINT_PICK` 另含 `LeaveCanvasRetain` 与 `PopRequiresOwner`。

**栈 API（`xnCanvas`）**

- `GetMouseStatus()`：栈顶 `status`；空栈等价 `xnMOUSE_VIEW`。
- `TopMouseStatusEntry()`：栈顶整条目；空栈 `nullptr`。
- `PushMouseStatus(int)`：兼容层 → `makeXnMouseStatusEntry(status, nullptr)`。
- `PushMouseStatus(entry)`：按 **`(status, owner)`** 去重（删旧项）再压栈顶；不同 owner 的同 status 可并存。
- `PopMouseStatus()`：弹栈顶；栈顶带 `PopRequiresOwner` 时 Debug 断言且不弹。
- `PopMouseStatus(void *owner)`：仅栈顶 `owner` 匹配时弹出（否则 `Q_ASSERT`）。
- `RemoveMouseStatus(int)`：按 **status 值** 删第一个匹配项（与 owner 无关）；空栈补 VIEW。
- `ClearMouseStatus()`：清空后压回 VIEW 条目。
- 凡改动栈：`UpdateOwnShipCenterBlock()`（栈顶非 VIEW → Block 本船中心，否则 Unblock）+ `MouseStatusChanged(int)`。

**动作层读栈**

- 事件分发仍用 `GetMouseStatus()` → `xnMouseAction` 各 `OnXxx` 分支。
- `OnRightUp` / `OnLeaving` 等读 **`TopMouseStatusEntry()->stackFlags`**（如 `RightUpRetain`、`LeaveCanvasRetain`），不再用 `GetPickTarget()` 推断是否 Pop。

### 原有问题

| 问题                                      | 影响                               |
| --------------------------------------- | -------------------------------- |
| 栈元素仅为 `int`，Push 按值去重、Remove 按值删中间项     | Push/Pop 配对被破坏                   |
| 同一状态被多窗口共用（如 `xnMOUSE_CHART_PICK`）      | 一方 Pop 会误删他人状态                   |
| 无属主，Pop 只能盲弹栈顶                          | 全靠人工保证配对                         |
| `RemoveMouseStatus` 弹空补 VIEW 时未 Unblock | 本船中心控制 Block/Unblock 不对称（存量 bug） |

场景：水文信息窗口进入海图拾取状态后，打开航线计划窗口进入新建航线状态，无法正常结束航线创建。
解决方案：需要记忆上一次水文信息拾取状态，等新建航线状态结束后，恢复水文拾取状态。

### 现有架构

```mermaid
flowchart TB
  subgraph widgets["各 Widget / Panel"]
    W1["makeXnMouseStatusEntry + Push\n或 PushMouseStatus(int)"]
    W2["PopMouseStatus(owner)\n或 PopMouseStatus()"]
  end

  subgraph policy["Action/xnMouseStatus.cpp"]
    PF["xnMouseStatusStackFlagsFor(status)"]
    MK["makeXnMouseStatusEntry"]
    PF --> MK
  end

  subgraph canvas["xnCanvas"]
    API["Push / Pop / Remove / Clear"]
    stack["vector xnMouseStatusEntry\nstatus · owner · stackFlags"]
    TOP["TopMouseStatusEntry()"]
    GET["GetMouseStatus() → status"]
    BLOCK["UpdateOwnShipCenterBlock"]
    API --> stack
    stack --> TOP
    stack --> GET
    API --> BLOCK
  end

  subgraph action["xnMouseAction"]
    PERF["PerformMouseAction\n按 GetMouseStatus 分发"]
    RU["OnRightUp / OnLeaving\n读栈顶 stackFlags"]
  end

  subgraph ui["联动"]
    BAR["xnChartActionBar\nMouseStatusChanged"]
    PICK["CHART_PICK 回调\nGetPickTarget 等"]
  end

  W1 --> MK
  MK --> API
  W1 --> API
  W2 --> API
  GET --> PERF
  TOP --> RU
  PERF --> PICK
  API --> BAR
```

### Examples

UKC拾取

```cpp
void xnUKCCalculateWidget::pushOwnedControlPointPick(xnCanvas *canvas)
{
    canvas->PushMouseStatus(makeXnMouseStatusEntry(xnMOUSE_CONTROL_POINT_PICK, this));
}

void xnUKCCalculateWidget::popOwnedControlPointPick(xnCanvas *canvas)
{
    canvas->PopMouseStatus(this);
}

void xnUKCCalculateWidget::EnableCPPicked(ControlPointResults cps)
{
    xnCanvas *canvas = GetCurrentCanvas();
    // ...
    pushOwnedControlPointPick(canvas);
}

void xnUKCCalculateWidget::CleanCPPicked()
{
    // clear CP results
    popOwnedControlPointPick(GetCurrentCanvas());
}
```

### Planner

鼠标状态可以分为海图浏览 / 非海图浏览

| 模块                          | 负责的状态                                                             |
| --------------------------- | ----------------------------------------------------------------- |
| `xnToolBarWidget`           | `MOVE_SHIP`、`QUICK_MEASURE`、`VRMEBL_FIXED/FREE`、`CHART_PICK`（API） |
| `xnVoyagePlannerWidget`     | `ROUTE_DESIGN`、`ROUTE_EDIT`、`ROUTE_DELETE_WP`                     |
| `xnVRMEBLPanel`             | `VRMEBL_*_EDIT`                                                   |
| `xnLOPPanel`                | `LOP`、`SELECT_LOP`                                                |
| `xnManualUpdatesWidget`     | `MANUAL_ADD/MOVE/DELETE/MODIFY`                                   |
| `xnMarinersFeatureWidget`   | `MARFEA_ADD*` 四类                                                  |
| `xnMarinersNoteWidget`      | `MARNOTE_ADD`                                                     |
| `xnWaterDepthWidget`        | `CHART_PICK`                                                      |
| `xnWaterLevelPreviewWidget` | `CHART_PICK`（经信号）                                                 |
| `xnUKCCalculateWidget`      | `CONTROL_POINT_PICK`                                              |

先从不会影响别的功能的状态开始重构，只要本窗 Push/Pop 成对，中途大规模返工的风险很低。

- [x] UKC控制点拾取：`xnUKCCalculateWidget::EnableCPPicked`
- [x] 海图拾取：`xnWaterDepthWidget` ，`xnWaterLevelPreviewWidget`
- [ ] 添加4种物标：`xnMarinersFeatureWidget`
- [ ] 4种手动更新：`xnManualUpdatesWidget`
- [ ] 添加船员备注：`xnMarinersNoteWidget`
- [ ] LOP：`xnLOPPanel`
- [ ] 3种航线航点编辑：`xnVoyagePlannerWidget`
- [ ] EBL/VRM：`xnToolBarWidget`，`xnVRMEBLPanel`
- [ ] 物标查询
- [ ] 海图浏览

### Compile

```sh
msbuild ECDIS.vcxproj /p:Configuration=Release /p:Platform=x64 /m /v:m
```
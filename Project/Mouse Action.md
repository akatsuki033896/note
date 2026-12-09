---
tags:
  - Working
  - Enhancement
---
## Files

- `xnMouseEvent.h/.cpp`：封装鼠标事件——按下/释放/拖拽/双击/滚轮/进离窗口，及修饰键（Shift/Ctrl/Alt）、坐标、滚轮增量。
- `xnMouseAction`：状态分发器，`PerformMouseAction` 按画布当前 `xnMouseStatus` 把事件路由到各 OnXxx 分支，实现浏览、绘制、编辑等交互逻辑。
- `xnMouseStatus.h`：状态枚举，每个状态对应一个光标（新增状态须同步添加 cursor，顺序一一对应）

## Mouse Status

| 分类          | 状态                                                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| 浏览          | `xnMOUSE_VIEW`（正常浏览）、`xnMOUSE_NORMAL`、`xnMOUSE_UNVALID`（海图边缘无效）                                                        |
| 视图操作        | `xnMOUSE_ZOOM_PART`（局部放大）                                                                                              |
| 活动距标圈/电子范围线 | `xnMOUSE_VRMEBL_FREE`（任意点为中心）、`xnMOUSE_VRMEBL_FIXED`（本船为中心）、`xnMOUSE_VRMEBL_FREE_EDIT`、`xnMOUSE_VRMEBL_FIXED_EDIT`（编辑） |
| 测量/查询       | `xnMOUSE_QUICK_MEASURE`（快速测量）、`xnMOUSE_OBJ_QUERY`（物标查询）                                                                |
| 航线          | `xnMOUSE_ROUTE_DESIGN`（设计）、`xnMOUSE_ROUTE_EDIT`（编辑航点）、`xnMOUSE_ROUTE_DELETE_WP`（删除航点）                                  |
| 边缘跳转        | `xnMOUSE_GOTO_UP/DOWN/LEFT/RIGHT` 及 4 个斜角 `LEFT_UP/LEFT_DOWN/RIGHT_UP/RIGHT_DOWN`（共 8 个）                               |
| 本船          | `xnMOUSE_MOVE_SHIP`（移动本船位置）                                                                                            |
| 定位          | `xnMOUSE_LOP`（LOP 定位）、`xnMOUSE_SELECT_LOP`（选择 LOP 定位线）                                                                 |
| 手动更新        | `xnMOUSE_MANUAL_ADD/MOVE/DELETE/MODIFY`（添加/移动/删除/修正，共 4 个）                                                             |
| 船员备注/物标     | `xnMOUSE_MARNOTE_ADD`、`xnMOUSE_MARFEA_ADDPOINT/LINE/AREA/CIRCLE`（添加点/线/区域/圆，共 4 个）                                     |
| 海图拾取        | `xnMOUSE_CHART_PICK`（水位实时预览/水深水位/表层流）、`xnMOUSE_CONTROL_POINT_PICK`（拾取 UKC 控制点）                                         |

### 存储方式

`vector<int> m_mouseStatus` 按栈使用

- `GetMouseStatus()`：返回栈顶（`back()`），栈空返回 `xnMOUSE_VIEW`。
- `PushMouseStatus(status)`：先在栈里查找同值项，找到则**删掉旧项**再压栈顶（同值去重 + 移到栈顶）；非 VIEW 状态附带 `xnOwnShipCenterCtr::Block()`；发 `MouseStatusChanged`。
- `PopMouseStatus()`：`pop_back()`；空栈补一个 VIEW；栈顶回到 VIEW 时 `Unblock()`；发信号。
- `RemoveMouseStatus(status)`：按值删除**第一个**匹配项（不管是否栈顶），空则补 VIEW；发信号。
- `ClearMouseStatus()`：清空后压回 VIEW。

### Fix

按 skill 风格修订后的设计（Qt 类保留 Qt 惯例，新增类型遵循 skill）：

**1. 状态强类型化**

```cpp
enum class xnMouseStatus : std::uint8_t { kView, kZoomPart, kVrmEblFree, /*...*/ };
```

`enum class` + 显式底层类型，堵死裸 int 混用（现在 API 全是 `const int&`，任何 int 都能塞进来）。存量调用点用机械替换迁移，信号 `MouseStatusChanged` 参数随之改类型。

**2. 栈条目 = 数据类（纯 struct，无逻辑）**

```cpp
struct MouseStatusEntry {
    xnMouseStatus status{};
    void *owner{};   // 借用指针，属主窗口拥有它
};
```

公开字段、聚合初始化、无 getter/setter。

**3. xnCanvas 的栈与 API（Qt 成员保留 `m_`，按 skill 收紧签名）**

```cpp
std::vector<MouseStatusEntry> m_mouseStatus;   // 保持 vector，不用 std::stack

xnMouseStatus GetMouseStatus() const;                      // 栈顶，空则 kView
void PushMouseStatus(MouseStatusEntry const &entry);       // 直接压栈，不去重
bool PopMouseStatus(void *owner_);                         // 栈顶且 owner 匹配才弹
void RemoveAllOfOwner(void *owner_);                       // 窗口关闭兜底清理
auto FindMouseStatus(xnMouseStatus status) const
    -> std::optional<std::size_t>;                         // 替代 -1 哨兵
```

- 去 Pop 的值语义配对问题：状态可嵌套，Pop 按属主；不匹配时 `assert` + 返回 false。
- `bool PopMouseStatus` 属“命令失败”场景，skill 允许的 bool fallback；查询类返回值一律不用哨兵。

**4. 副作用收口**

Push/Pop/Remove 三条路径末尾都调同一个私有 `UpdateOwnShipCenterBlock()`（栈顶非 VIEW 则 Block，否则 Unblock），消除现存的 Remove 路径不对称 bug。

**5. 拆掉两处线性增长成本**

- 光标不再靠“枚举顺序 ↔ 数组顺序”隐式对应，改成一个 `CursorForStatus(xnMouseStatus)` switch，一处定义。
- `IsChartEditingStatus` 的白名单 switch 集中在一处即可（闭集、无多态需求，按 skill 的 pragmatics 不上 State 类）。

一句话：`enum class` 强类型 + 带 owner 的纯数据条目 + 按属主配对的严格 LIFO + 单一副作用收口点；容器仍是 `vector`，不加虚函数、不做过度抽象。
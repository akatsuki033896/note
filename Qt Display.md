---
tags:
  - Working
  - QtWidget
---
## `QWidget`

docs: https://doc.qt.io/qt-6/zh/qwidget.html

所有用户界面对象的基类，继承自 `QObject`

### 常用公共 API

docs: https://doc.qt.io/qt-6/zh/qwidget.html#public-functions

| 功能              | 函数                                                                             |
| --------------- | ------------------------------------------------------------------------------ |
| 确保该控件及其子控件已样式应用 | void ensurePolished() const                                                    |
| 调整控件的大小以适应其内容   | void	adjustSize()                                                              |
| 设置控件宽度高度        | void	setFixedSize(int w, int h)                                                |
| 设置控件大小策略        | void setSizePolicy(QSizePolicy::Policyhorizontal, QSizePolicy::Policyvertical) |

### 窗口创建的父对象的选择

窗口创建的父对象的选择决定该控件的生命周期。窗口挂在功能面板页面 `QWidget` 上，页面挂进堆栈后启动即 `hide`，导致窗口随之消失、锚定坐标落进面板域错位。因此贴图工具窗统一以**画布为父级**创建（`new X(GetCurrentCanvas(), ...)`），与锚定函数的坐标口径一致。

## `QDialog`

docs: https://doc.qt.io/qt-6/qdialog.html

继承自 `QWidget`，用于执行短期任务或与用户进行简要交互的窗口，支持模态和非模态显示，启动模态交互并返回结果。

### 右上角关闭窗口不等于析构

某些时候希望在某个 `QDialog` 关闭的时候做一些清理操作，比如对一个拾取功能的信息显示窗，关闭的时候清除计算结果等。

#### 在堆上创建

```cpp
MyDialog *dlg = new MyDialog(this);
```

点击关闭按钮后，窗口只是隐藏，**内存不会释放，析构函数也不会执行**。如果你再次调用 `show()` 或 `exec()`，它依然能显示出来（且保留之前的数据）

- 如果指定了父对象（如传入 `this`），会在**父窗口销毁时**一并析构。
- 如果没有指定父对象（`new MyDialog(nullptr)`），且你不手动 `delete`，就会造成**内存泄漏**。

如果在堆上创建，且希望点击右上角关闭时立即销毁释放内存，可以在构造函数或创建后加上属性：

```cpp
dlg->setAttribute(Qt::WA_DeleteOnClose);
```

#### 在栈上创建

在函数局部作用域中直接定义对象并阻塞显示，点击关闭后，`exec()` 结束并返回，代码继续向下执行。**当离开当前函数作用域时，对象会自动析构**。（局部变量生命周期到了，不是关闭导致

```cpp
MyDialog dlg(this); dlg.exec();
```

## `QLabel`

docs: https://doc.qt.io/qt-6/zh/qlabel.html

### 设置样式

```cpp
label->setStyleSheet(QStringLiteral("font-size: 13pt;")); // 设置某个控件的字体
setStyleSheet(QStringLiteral("QLabel { font-size: 8.5pt; }")); // 设置一组字体，在窗口/父控件上用类型选择器规则下发，如整窗英文界面标签统一缩小
```

### 常用属性

| 功能   | 函数                              | 文档                                                   |
| ---- | ------------------------------- | ---------------------------------------------------- |
| 文本对齐 | **setAlignment**(Qt::Alignment) | https://doc.qt.io/qt-6/zh/qt.html#AlignmentFlag-enum |
| 换行   | **setWordWrap**(bool _on_)      |                                                      |
| 缩进   | **setIndent**(int)              | https://doc.qt.io/qt-6/zh/qlabel.html#indent-prop    |
| 边距宽度 | **setMargin**(int)              |                                                      |

一般使用 `setWordWrap()` 换行，但是这个函数换行行为不可控，有需要的情况直接用 `\n` 拼个字符串得了

## `QFrame`

docs: https://doc.qt.io/qt-6/zh/qframe.html#details

`QFrame` 类是具有边框的小部件的基类

`QFrame` 是 `QLabel` 的父对象，因此 `QLabel` 也可以设置它的样式属性，同时也是 `QWidget` 的子对象

对于全局覆盖 `.qss` 的情况，控件可以设置 `border: none` 隐藏，`max-height` 设置粗细最大值

```cpp
line->setStyleSheet(QStringLiteral("border: none; background-color: #3a93c1; max-height: 1px;"));
```

## `QChar`

特殊字符使用 `QChar()` 例如 `QChar(0x25CF)` 表示一个圆点。注意某些字符可能根据桌面环境不同和字体不同显示会有异常。

## 按钮 / `QPushButton` / `QToolButton`

同理使用 `setStyleSheet` 可以设置按钮 `QPushButton`，`QToolButton` 等样式

```cpp
ui.wpButton->setStyleSheet(QStringLiteral("background-color: #2e5473; border: none;"));

ui.wlChangeButton->setIconSize(QSize(20, 20)); // 大小  
ui.wlChangeButton->setAutoRaise(true);  
QString iconPath = QString("./images/%1/water_level.png").arg(ThemeDirName()); // 图标路径  
ui.wlChangeButton->setIcon(QIcon(iconPath));
```

## `SetStyleSheet` 给控件应用 css 样式

docs(样式表语法): https://doc.qt.io/qt-6/zh/stylesheet-syntax.html

首先要先有一个应用到全局的 `.qss`，因为全局的 `.qss` 样式优先级更高，覆盖了控件本身的样式，例如对 `QLabel` 单独使用 `setFont()` 不生效。通过类型选择器和属性选择器进行匹配。

- 类型选择器：按控件的 C++ 类名进行匹配，会同时作用于该类及其所有子类的实例
- 属性选择器：根据控件的Qt 属性（`Q_PROPERTY` 定义的静态属性，或通过 `setProperty()` 设置的动态属性）进行匹配

```css
QPushButton {
    background-color: #2b7de9;
    color: white;
    border-radius: 4px;
} /* 类名 { 属性: 值; } */

QPushButton[flat="false"] {
    border: 1px solid #888;
} /* 类名[属性名="属性值"] */
```

### 通过 `QWidget` 容器隔离 QSS 样式作用范围

需求：添加上下边框，内部填充颜色，字号加粗

如果这个样式表设置在较大的父 `QWidget` 上，那么它可能会影响这个父控件下面其他 `QLabel`，因此，可以在标题 `QLabel` 外面增加一个 `QWidget`，专门作为样式容器，使得选择器规则只作用于其内部 `QLabel`

```css
background-color: #2e5473;  
border-top: 1px solid #3a93c1;  
border-bottom: 1px solid #3a93c1;  
QLabel { color: #73bfe4; font-weight: bold; }
```

```cpp
ui.label->setStyleSheet(QStringLiteral("background-color: #2e5473; border-top: 1px solid #3a93c1; border-bottom: 1px solid #3a93c1; QLabel { color: #73bfe4; font-weight: bold; }"));
```

## 布局处理常见问题

### 高 DPI下固定像素窗口内容被裁切

ui文件用 layoutWidget（绝对 geometry）和固定窗口尺寸会导致内容被裁切，希望每个控件自适应恰好完整展示，可以让顶层 `QLayout` 直接挂根控件：

- ui 结构：`root → QVBoxLayout → 各行控件`
- 窗口尺寸由布局 `sizeHint` 经对话框既有顶层 `mainLayout` 自动推导，对话框 `setSizePolicy(QSizePolicy::Fixed, QSizePolicy::Fixed)` 时按 `sizeHint` 固定


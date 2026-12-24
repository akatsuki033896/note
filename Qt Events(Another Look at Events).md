---
tags:
  - Research
  - Qt
---
# Qt 事件机制重点整理（基于 Qt 5.15.2）

本文整理《Another Look at Events》中仍然有效的核心模型，并把基于 Qt 3 的类名和示例更新到 Qt 5.15.2。原文链接见文末。

## 过时内容更新

| 原文写法或结论                                                                     | Qt 5.15.2 写法或结论                                                                                       |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `QApplication::postEvent()`、`sendEvent()`、`sendPostedEvents()` 和 `notify()` | 通用事件代码写 `QCoreApplication` 的同名接口；Widgets 应用通过继承使用这些接口。                                                |
| `QApplication::exec()`                                                      | 按应用类型选择：控制台程序用 `QCoreApplication::exec()`，GUI 程序用 `QGuiApplication::exec()` 或 `QApplication::exec()`。 |
| `QCustomEvent`                                                              | 继承 `QEvent`，用 `QEvent::registerEventType()` 注册类型。                                                     |
| `customEvent(QCustomEvent *event)`                                          | 写 `customEvent(QEvent *event)`，在函数内检查 `type()` 后转换到具体子类。                                              |
| `Key_X`、`Key_Escape`                                                        | 用限定枚举 `Qt::Key_X`、`Qt::Key_Escape`。                                                                   |
| 1024 以下的值保留给预定义事件                                                           | 用户事件取值范围是 `QEvent::User` 到 `QEvent::MaxUser`，优先用 `QEvent::registerEventType()` 注册。                    |
| 信号和槽总是同步                                                                    | 直接连接通常同步；`Qt::QueuedConnection` 会把槽调用排入接收者线程的事件队列。                                                    |

原文的 `postEvents()` 应写作现行 API `postEvent()`。

## 事件的三种来源和派发方式

Qt 事件按生成和派发方式可分为三类：

- 自发事件（spontaneous event）由窗口系统生成，先进入系统队列，再由事件循环处理。
- 投递事件（posted event）由 Qt 或应用生成，先进入 Qt 的事件队列，再由事件循环处理。
- 发送事件（sent event）由 Qt 或应用生成，直接派发给目标对象，不经过事件循环排队。

应用对象调用 `exec()` 后进入事件循环。事件循环通常先处理已有的投递事件，再处理自发事件，最后处理处理自发事件期间新增的投递事件。

## 重绘、压缩和强制派发

控件首次显示、重新可见或需要刷新时，Qt 最终会在其事件处理路径中调用 `paintEvent()`。应用层通常调用 `QWidget::update()`：它会合并短时间内的重绘请求，等到事件循环继续时再执行重绘。`QWidget::repaint()` 则立即派发重绘，适合必须马上完成的少数场景。

`update()` 合并请求可减少连续刷新带来的工作量。原文列出的可压缩事件类型来自 Qt 3；在 Qt 5.15 的 Widgets 实现中，合并机制已围绕 `QEvent::UpdateRequest`、`QEvent::LayoutRequest`、`QEvent::Resize`、`QEvent::Move` 和 `QEvent::LanguageChange` 等类型实现。不要把原文的类型列表原样迁移到新代码。

需要在当前线程立即处理已投递事件时，调用 `QCoreApplication::sendPostedEvents()`。这个函数必须在接收者所属线程调用；接收者为 `nullptr` 时作用于所有对象，`event_type` 为 0 时处理该接收者的全部已投递事件。

## 投递和发送事件

通用入口是 `QCoreApplication::postEvent()` 和 `QCoreApplication::sendEvent()`。多数业务代码不需要直接调用它们，Qt 会在合适位置代为生成事件，例如 `update()` 和 `repaint()`。

```cpp
// 投递：立即返回，队列拥有事件并在处理后删除它(排队执行)
QCoreApplication::postEvent(mainWin, new QKeyEvent(
    QEvent::KeyPress,
    Qt::Key_X,
    Qt::NoModifier,
    QStringLiteral("X")));
```

```cpp
// 发送：立即派发，调用方继续拥有事件(立即执行)
QKeyEvent event(
    QEvent::KeyPress,
    Qt::Key_X,
    Qt::NoModifier,
    QStringLiteral("X"));
const bool handled = QCoreApplication::sendEvent(mainWin, &event);
```

投递事件必须用 `new` 在堆上创建。事件进入队列后不要继续访问它。`postEvent()` 是线程安全的，第三个参数 `priority` 默认为 `Qt::NormalEventPriority`，相同优先级按投递顺序处理。发送事件通常在栈上创建。`sendEvent()` 返回事件处理路径给出的结果。

## 自定义事件类型

Qt 5.15 不再使用原文中的 `QCustomEvent`。自定义事件应继承 `QEvent`，并优先用 `QEvent::registerEventType()` 动态注册类型，避免和其他模块手工写出的类型值冲突。用户事件取值范围是 `QEvent::User` 到 `QEvent::MaxUser`；注册函数返回 `-1` 表示不可用，不应继续使用该事件类型。

```cpp
class MyEvent : public QEvent
{
public:
    static QEvent::Type registeredType()
    {
        static const QEvent::Type type =
            static_cast<QEvent::Type>(QEvent::registerEventType());
        return type;
    }

    explicit MyEvent() : QEvent(registeredType()) {}
};

QCoreApplication::postEvent(receiver, new MyEvent);
```

接收者重写 `customEvent()` 时检查类型，再转换到具体事件类：

```cpp
void MyLineEdit::customEvent(QEvent *event)
{
    if (event->type() == MyEvent::registeredType()) {
        auto *myEvent = static_cast<MyEvent *>(event);
        // 使用 myEvent 中的数据。
    } else {
        QLineEdit::customEvent(event);
    }
}
```

相比普通函数调用，事件的优点是可以选择同步或异步派发，并且能被过滤器统一处理。Qt 5 的信号和槽不再只能同步：直接连接通常像普通函数调用一样立即执行，队列连接会先返回发送方代码，稍后在接收者线程执行槽。

## 事件处理和过滤的五个入口

从局部到全局，可用入口包括：

1. 重写具体事件处理函数，例如 `paintEvent()` 和 `keyPressEvent()`。这是最常用的方式。
2. 重写 `QObject::event()`。它是对象事件的统一入口，默认实现会把事件转发给具体处理函数；未处理的事件应调用基类实现。
3. 通过 `QObject::installEventFilter()` 在目标对象上安装过滤器。过滤器对象先看到目标对象的事件。
4. 在应用对象上安装全局过滤器，例如 `qApp->installEventFilter(filter)`，或使用 `QCoreApplication::instance()->installEventFilter(filter)`。Qt 5.15 支持多个应用级过滤器，但文档说明它们只处理主线程对象的事件。
5. 重写 `QCoreApplication::notify()`。它位于 Qt 5.15 所有线程事件派发的底层，控制范围最大，但同一时刻只能有一个生效的子类实现。

过滤器处理事件时，`eventFilter()` 返回 `true` 会阻止事件继续派发；返回 `false` 则让事件继续走向目标对象。

## accept、ignore 和事件传播

可传播事件对象有 `accept()` 和 `ignore()`。特定事件处理函数进入时默认接受事件；`QWidget` 中未处理事件的默认实现通常会调用 `ignore()`。因此，处理事件时不要调用基类实现，未处理时把事件交给基类实现通常就够了。

```cpp
void MyFancyWidget::keyPressEvent(QKeyEvent *event)
{
    if (event->key() == Qt::Key_Escape) {
        doEscape();
    } else {
        QWidget::keyPressEvent(event);
    }
}
```

上例中的 Esc 键不会传播到父控件，其他按键交给 `QWidget::keyPressEvent()` 后会继续传播。按键、鼠标、滚轮、手写板和上下文菜单等事件都可能按这条路径传播；某个目标未处理时，Qt 会尝试父控件，直到顶层控件。

不要把 `QEvent::accepted` 和 `event()` 返回值混为一谈。accepted 标志主要用于特定处理函数与 `event()` 之间；`event()` 返回 `true` 表示事件已被识别并处理。简化后的转换关系如下：

```cpp
case QEvent::KeyPress:
    keyPressEvent(static_cast<QKeyEvent *>(event));
    return event->isAccepted();
```

关闭事件不是普通传播事件。`QCloseEvent::accept()` 表示同意关闭：控件会隐藏，如果设置了 `Qt::WA_DeleteOnClose`，还会销毁。`QCloseEvent::ignore()` 表示拒绝关闭，控件保持原状。重写 `closeEvent()` 时应明确写出两个分支：

```cpp
void MainWindow::closeEvent(QCloseEvent *event)
{
    if (userReallyWantsToQuit()) {
        event->accept();
    } else {
        event->ignore();
    }
}
```

## 来源

- 原文：[Another Look at Events](https://thinkinginqt.com/another-look-at-events/another-look-at-events.html)
- Qt 5.15 文档：[QEvent](https://doc.qt.io/qt-5.15/qevent.html)、[QCoreApplication](https://doc.qt.io/qt-5.15/qcoreapplication.html)、[QObject](https://doc.qt.io/qt-5.15/qobject.html)、[QKeyEvent](https://doc.qt.io/qt-5.15/qkeyevent.html)、[QCloseEvent](https://doc.qt.io/qt-5.15/qcloseevent.html)

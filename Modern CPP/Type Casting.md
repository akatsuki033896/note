---
tags:
  - Parallel101
---

旧的转型(C 的强制类型转换)

```c
double pi = 3.14159;
int integer_pi = (int)pi; // 强制将 double 转为 int，结果为 3（截断小数）
```

新的转型(C++)

```cpp
const_cast<T>(exp); // 将对象的常量性转除
dynamic_cast<T>(exp); // 安全向下转型
reinterpret_cast<T>(exp); // 低级转型
static_cast<T>(exp); // 强迫隐式转换
```

## `static_cast<T>`：强迫隐式转换

1. 普通类型转换例如 `int` 转 `double`
2. `void*` 转为别的类型指针
3. non-const 转为 const（不可以 const 转为 non-const，要用 `const_cast` )
4. pointer-to-base 转为 pointer-to-derived

### 普通类型转换

```cpp
enum class ErrorType {
	Success = 0,
	Invalid1,
	Invalid2,
	...
};

QString getErrorInfo(ErrorType err) {
	return QObject::tr("Error code: %1").arg(static_cast<int>(err));
}
```

这里的 `static_cast<int>` 作用是将 `enum` 的错误类型转为整型的错误码。

### 将 `void*` 转为别的类型的指针

```cpp
class WidgetManager {
	static WidgetA* m_wdtA = nullptr;
	static WidgetB* m_wdtB = nullptr;
    static WidgetC* m_wdtC = nullptr;
	...
protected:
	WidgetManager();
	~WidgetManager(void);
public:
	static void* getWidgetA() { return m_wdtA; }
	static void* getWidgetB() { return m_wdtB; }
	...
};

// in other .cpp
WidgetA* wdt = static_cast<WidgetA*>(WidgetManager::getWidgetA());
if (wdt) {
	// do something ...
}
```

该案例中 `WidgetManager` 是一个窗口管理类，管理多种不同类型窗口，接口返回 `void*` 类型的指向该窗口的指针。`void*` 是一种 C 风格的通用对象指针类型，可以保存任意对象类型的指针，但 `void*` 并不意味着窗口管理器真正实现了多态，它只是抹去了指针的具体类型信息。

使用 `static_cast` 的目的是后续需要使用 `WidgetA*` 类型指针，但是现在由于某些问题使用了 C 风格只能返回 `void*`，C++ 不允许将 `void*` 隐式转换为其他具体类型的指针，因此需要显式类型转换。

```cpp
void* ptr = WidgetManager::getWidgetA(); // compile error
WidgetA* wdt = static_cast<WidgetA*>(WidgetManager::getWidgetA()); // ok
```

什么时候使用：使用  `static_cast<WidgetA*>` 时必须已经确定函数 `getWidgetA()` 虽然声明上返回 `void*`，实则返回的变量是 `WidgetA*` 类#型，这个原则适用于所有 `static_cast` 转换，也就是**你很确定你要转什么的时候再用**。

### 派生

```cpp
struct Base {
	int i;
}

struct Derived: Base {
	int j;
}

int main() {
	Base* b = new Base;
	Derived* d = b; // 使用继承类指针来存储基类指针并访问指向的内容
	d->j; // error
}
```

基类到派生类的隐式转换（向下转换）是被禁止的，因为创建基类的时候只分配 4byte 的空间，创建的时候根本不知道你要把它作为派生类来访问，基类也没有派生类有的元素 `j`，访问的时候 `d->j` 就出错了。但是可以把派生类转成基类（向上转换），因为派生类是有 `i` 的。

```cpp
Base* b = new Derived;
Derived* d = static_cast<Derived*>(b);
```

如果创建派生类但由于某些情况（不小心存错 / 设计模式的多态要求 / 兼容问题）使用基类存储，就是进行了向上转换。现在想要把他向下转换，但是 C++ 不允许这样。只有很确定基类指针里面装了派生类，才可以使用 `static_cast<Base>` 转换，否则会产生未定义行为。

## `dynamic_cast<T>`

程序员自己要确保基类里面的东西都是你真正想要转换的派生类非常麻烦。因此提出了新的方案，在派生类里加上 `flag` 变量，如果是基类构造的就初始化为 `0`，是派生类A构造的就初始化为 `1`，派生类B构造的就为 `2`，这就是 `dynamic_cast`

TODO

## `const_cast<T>`

TODO

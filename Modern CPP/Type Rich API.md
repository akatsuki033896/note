---
tags:
  - Parallel101
---
Reference: https://parallel101.github.io/cppguidebook/type_rich_api/#api

## 结构体传参

**传参传结构体**：传结构体可以避免传错参数，避免修改参数的时候很麻烦

```cpp
struct UKCRequest
{
    GsCoordinates polygon;
    double draft{ 0 };
    double ukcLimit{ 0.5 };
    double threshold{ 0.3 };
    uint64_t timestamp{ 0 };
    int geojsonIndent{ -1 };
};

/**
 * @brief      calculate ukc
 * @param[in]  req    - the request param for ukc calculation
 * @param[out] none
 * @return     none
 */
void CalcUKC(const UKCRequest &req); // good

void CalcUKC(double& draft, double& ukcLimit, double& threshold, uint64_t& timestamp, int& geojsonIndent); // bad
```

**初始化结构体直接调用**：调用的时候不指定结构体内参数的值的时候会使用结构体定义的时候的值

```cpp
UKCRequest BuildUKCRequest()
{
    UKCRequest req;
    req.draft = 1;
    // ...
    return req;
}
CalcUKC(req);

// another way to use it
CalcUKC({.draft = 1, .ukcLimit = 0.5, .timestamp = 0, .geojsonIndent = -1}); // threshold = 0.3
```

**返回类型和参数类型最好都是结构体**：不要返回 `std::pair<T>`，会把 `first` 和 `second` 搞反但编译器完全不提示

```cpp
struct TimeWindow
{
    uint64_t startTime{ 0 };
    uint64_t endTime{ 0 };
}; // good

std::pair<uint64_t> TimeWindow; // bad
```

## 类型即注释

变量名要让人一眼可以看出来函数在干什么

```cpp
void foo(char *x);
```

1. 0结尾字符串，只读，但是作者忘了加 `const`
2. 指向单个字符，用于返回单个 `char`（指针返回仙人）
3. 指向一个字符数组缓冲区，用于返回字符串，但缓冲区大小的确定方式未知

**类型写得好可以起到注释的作用**

```cpp
void foo(string x); // 传入一个字符串参数

string foo(); // 返回一个字符串
void foo(string &x); // 通过引用传参的方式返回一个字符串

void foo(vector<uint8_t> x); // 8 位无符号整数组成的数组
void foo(span<uint8_t> x); // 8 位无符号整数的数组切片
void foo(string_view x); // 一个字符串的切片，可能是作者想要避免拷贝开销
```

**使用类型别名 `using` 提高语义可读性**

```cpp
struct TimeWindow
{
    uint64_t startTime{ 0 };
    uint64_t endTime{ 0 };
};

using TimeWindows = std::vector<TimeWindow>;
```

## 不要返回裸指针

```cpp
BookInfo* foo(ISBN isbn);
std::unique_ptr<BookInfo> foo(ISBN isbn);
BookInfo& foo(ISBN isbn);
BookInfo foo(ISBN isbn);
```

返回指针可以有下面几种意思：
1. 指向一个内存中已经存在的书目项，由 foo 负责管理这片内存
2. 返回一个 new 出来的 BookInfo 结构体，由用户负责 delete 释放内存
3. 返回的是一个 BookInfo 数组，指针指向数组的首个元素，数组长度的判定方式未知
4. 有可能返回 NULL 表示找不到

返回智能指针：

foo 会负责管理 BookInfo 对象的生命周期，把所有权转移给了用户，因为 `unique_ptr`：

1. 独占所有权，不会与其他线程共享（排除可能多线程竞争的疑虑）
2. 生命周期已经移交给用户，unique_ptr 变量离开用户的作用域后会自动释放，无需手动 delete
3. 不会用于表示数组（如果要表示数组，会用 `unique_ptr<BookInfo[]>` 或者 `vector<BookInfo>`）
4. 但是 `unique_ptr` 可以为 `NULL`，如果不小心返回了空指针你根本不知道

返回引用：

foo 会负责管理 BookInfo 对象的生命周期，用户获得的只是一个临时的引用，并不持有所有权，这是因为引用：

1. 一定不会是 NULL（排除可能返回 NULL 的疑虑）
2. 无法 delete 一个引用（排除可能需要用户负责释放内存的疑虑）
3. 不会用于表示数组（排除可能返回数组首元素指针的疑虑）

如果要转移所有权的话，我直接返回 BookInfo 本身不就行了？ 除非 BookInfo 特别大，大到移动返回的开销都不得了。 直接返回类型本身，就是一定不可能为空的，且也能说明移交了对象所有权给用户。

## 强类型封装

**传参数尽量使用结构体**，防止传入参数填错

```cpp
ssize_t read(int fd, char *buf, size_t len); // Linux System API
// fd - 文件句柄，int 类型
read(32, buf, fd);

struct FileHandle {
    int handle;
    explicit FileHandle(int handle) : handle(handle) {}
};

ssize_t read(FileHandle handle, char *buf, size_t len);
read(32, buf, fd); // 编译报错：无法将 int 类型的 32 隐式转换为 FileHandle！
read(FileHandle(32), buf, fd); // 编译通过了
```

### `std::chrono`

Unix 时间戳用一个数字来表示时间点，数字的含义是1970 年 1 月 1 日 00:00:00 到现在有几秒。C 语言用一个 `time_t`，实际上是 `long` 的类型别名来表示时间戳，但它有一个严重的问题： 它可以被当成时间点，也可以被当成时间段，这就造成了巨大的混乱。

```cpp
time_t t0 = time(NULL);  // 时间点
...
time_t t1 = time(NULL);  // 时间点
time_t dt = t1 - t0;     // 时间段
```

可能会导致负号写错、分不清时间点还是时间段的问题而且编译器不报错

```cpp
chrono::system_clock::time_point last = chrono::system_clock::now();
...
chrono::system_clock::time_point now = chrono::system_clock::now();
chrono::system_clock::duration dt = now - last;
cout << "用了 " << duration_cast<chrono::seconds>(dt).count() << " 秒\n";
```

改完一看就知道哪个是时间点，哪个是时间段，用错了编译器会报错，单位转换不会混淆。

`chrono` 把 `time_t` 类型封装成了强类型的 `duration` 和 `time_point`

- `time_point` 表示一个具体的时间例如 2024 年 5 月 16 日 18:06:28
- `duration` 表示一段时间的长度，例如 1 天，2 小时，3 分钟，4 秒

## 空值语义 / `std::optional<T>`

```cpp
BookInfo *foo(ISBN isbn);
```

返回指针如果返回了 `NULL` 表示找不到书本，之后又对这个返回值进行解引用就会引发未定义行为。

C++17 引入 `optional<T>`，如果有值则值类型为 `T`，为空则值类型为 `nullopt`。如果一个函数可能成功返回 `T`，也可能失败，那就可以让他返回 `optional<T>`，用 `nullopt` 来表示失败

```cpp
std::optional<BookInfo> foo(ISBN isbn) {
    if (找到了) {
        return BookInfo(...);
    } else {
        return std::nullopt;
    }
}

auto book = foo(isbn);
if (book.has_value()) {  // book.has_vlaue() 为 true，则表示有值
    BookInfo realBook = book.value();
    print("找到了:", realBook);
} else {
    print("找不到这本书");
}
```

`optional` 类型可以在 if 条件中自动转换为 bool，判断是否有值，等价于 `.has_value()`：

```cpp
auto book = foo(isbn);
if (book) {  // (bool)book 为 true，则表示有值
    BookInfo realBook = book.value();
    print("找到了:", realBook);
} else {
    print("找不到这本书");
}
```

### 访问成员

optional 的 `.value()`，如果没有值，会抛出 `std::bad_optional_access` 异常。 用这个方法可以便捷地把“找不到书本”转换为异常抛出给上游调用者，而不用成堆的 if 判断和返回。

```cpp
BookInfo book = foo(isbn).value();
```

也可以通过 `.value_or(默认值)` 指定“找不到书本”时的默认值：

```cpp
BookInfo defaultBook;
BookInfo book = foo(isbn).value_or(defaultBook);
```

可以通过 * 运算符读取其中的值，等价于 `.value()`：

```cpp
auto book = foo(isbn);
if (book) {
    BookInfo realBook = *book;
    print("找到了:", realBook);
} else {
    print("找不到这本书");
}
```

optional 也支持 `->` 运算符访问成员：

```cpp
if (auto book = foo(isbn)) {
    print("找到了:", book->name);
    book->readOnline();
}
```

| 访问          | 描述              | 备注      |
| ----------- | --------------- | ------- |
| `o.value()` | o 里没有值，会抛出异常    |         |
| `*o`        | o 里没有值，会产生未定义行为 | 不检测是否为空 |
| `o->func()` | o 里没有值，会产生未定义行为 | 不检测是否为空 |

### 强类型枚举

强类型枚举，显式指定类型，避免传统 `enum` 隐式转换成 `int` 引入的问题，也可以显式指定为 `uint32_t` 等

```cpp
enum class FileHandle : int {};
```

```cpp
enum class Sex {
    Female = 0,
    Male = 1,
    Custom = 2,
};


enum class Sex : uint8_t {
    Female = 0,
    Male = 1,
    Custom = 2,
};

static_assert(sizeof(Sex) == 1);
```

- 枚举自动从 `0` 开始赋值，也可以自己指定
- 需要显式写出 `Sex::` 类型前缀
- 如果 Sex 范围很小，只需要 `uint8_t` 的内存就够，可以用这个语法指定枚举的类型为 `uint8_t`


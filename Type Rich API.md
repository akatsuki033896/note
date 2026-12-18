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


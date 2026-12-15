---
tags:
  - Parallel101
---
Reference: https://parallel101.github.io/cppguidebook/type_rich_api/#api

## 结构体传参

传结构体可以避免传错参数，避免修改参数的时候很麻烦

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

初始化结构体直接调用，调用的时候不指定结构体内参数的值的时候会使用结构体定义的时候的值。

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

返回类型和参数类型最好都是结构体，返回 `std::pair<T>` 会把 `first` 和 `second` 搞反但编译器完全不提示。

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

类型写得好可以起到注释的作用

```cpp
void foo(string x); // 传入一个字符串参数

string foo(); // 返回一个字符串
void foo(string &x); // 通过引用传参的方式返回一个字符串

void foo(vector<uint8_t> x); // 8 位无符号整数组成的数组
void foo(span<uint8_t> x); // 8 位无符号整数的数组切片
void foo(string_view x); // 一个字符串的切片，可能是作者想要避免拷贝开销
```

使用类型别名让人看得明白

```cpp
struct TimeWindow
{
    uint64_t startTime{ 0 };
    uint64_t endTime{ 0 };
};

using TimeWindows = std::vector<TimeWindow>;
```



---
title: "LearnOpenGL学习笔记"
source: "https://zhuanlan.zhihu.com/p/2019908025830372354"
author:
  - "[[水天宫]]"
published:
created: 2026-12-20
description: "VBOVBO（Vertex Buffer Object，顶点缓冲对象） 是一块在 GPU 显存中专门用来存储大规模顶点数据的内存区域。 由于将数据从 CPU（主板内存）发送到 GPU（显卡显存）相对较慢，如果每次绘制贴图都挨个发送顶点，会…"
tags:
  - "clippings"
---
[收录于 · 图形](https://www.zhihu.com/column/c_1692290795053555712)

6 人赞同了该文章

目录

## VBO

VBO（Vertex Buffer Object，顶点缓冲对象） 是一块在 GPU 显存中专门用来存储大规模顶点数据的内存区域。

由于将数据从 CPU（主板内存）发送到 GPU（显卡显存）相对较慢，如果每次绘制贴图都挨个发送顶点，会导致性能瓶颈。 **VBO允许你一次性将大量数据打包传送到GPU内存中** ，渲染时 GPU 可以直接高速读取本地显存，从而大幅提升效率。

1.定义定点数据

```glsl
// 顶点数据
float vertices[] = {
    //---- 位置 ----  ---- 颜色 ----     - 纹理坐标 -
    0.5f, 0.5f, 0.0f, 1.0f, 0.0f, 0.0f, 1.0f, 1.0f,  // 右上
    0.5f, -0.5f, 0.0f, 0.0f, 1.0f, 0.0f, 1.0f, 0.0f, // 右下
    -0.5f, -0.5f, 0.0f, 0.0f, 0.0f, 1.0f, 0.0, 0.0f, // 左下
    -0.5f, 0.5f, 0.0f, 1.0f, 1.0f, 0.0f, 0.0f, 1.0f  // 左上
};
```

2.生成VBO缓冲对象

```glsl
unsigned int VBO;
glGenBuffers(1, &VBO);
```

3.绑定

```glsl
glBindBuffer(GL_ARRAY_BUFFER, VBO);
```

将这个 ID 绑定到GL\_ARRAY\_BUFFER目标点上。因为 OpenGL 是状态机，这相当于告诉 OpenGL：“接下来针对GL\_ARRAY\_BUFFER的操作，都要作用在这个 VBO 上”。

4.传输数据

```glsl
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```

glBufferData是一个专门用来把用户定义的数据复制到当前绑定缓冲的函数。

第四个参数指定了我们希望显卡如何管理给定的数据。它有三种形式：

- GL\_STATIC\_DRAW ：数据不会或几乎不会改变。
- GL\_DYNAMIC\_DRAW：数据会被改变很多。
- GL\_STREAM\_DRAW ：数据每次绘制时都会改变。

GL\_STATIC\_DRAW 是性能提示，告诉显卡这些顶点数据只需传一次，以后基本不改动，请把它放在显存中读取最快的区域。

GL\_DYNAMIC\_DRAW或GL\_STREAM\_DRAW告诉显卡把数据放在能够高速写入的内存部分。

## 链接顶点属性

顶点着色器允许我们指定任何以顶点属性为形式的输入。这使其具有很强的灵活性的同时，它还的确意味着我们必须手动指定输入数据的哪一个部分对应顶点着色器的哪一个顶点属性。所以，我们必须在渲染前指定OpenGL该如何解释顶点数据。

1\. glVertexAttribPointer（解释数据格式）

```glsl
// 顶点数据
float vertices[] = {
    //---- 位置 ----  ---- 颜色 ----     - 纹理坐标 -
    0.5f, 0.5f, 0.0f, 1.0f, 0.0f, 0.0f, 1.0f, 1.0f,  // 右上
    0.5f, -0.5f, 0.0f, 0.0f, 1.0f, 0.0f, 1.0f, 0.0f, // 右下
    -0.5f, -0.5f, 0.0f, 0.0f, 0.0f, 1.0f, 0.0, 0.0f, // 左下
    -0.5f, 0.5f, 0.0f, 1.0f, 1.0f, 0.0f, 0.0f, 1.0f  // 左上
};
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 8*sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 8*sizeof(float), (void*)(3*sizeof(float)));
glEnableVertexAttribArray(1);
glVertexAttribPointer(2, 2, GL_FLOAT, GL_FALSE, 8*sizeof(float), (void*)(6*sizeof(float)));
glEnableVertexAttribArray(2);
```
- **`0`** **(index)**: 对应 Vertex Shader 中 `layout(location = 0)` 的输入变量。
- **`3`** **(size)**: 这个属性是由几个数字组成的？（位置是 `x,y,z`，所以是 3）。
- **[GL\_FLOAT](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#256%2C9)** **(type)**: 这些数字是什么类型的？（浮点数）。
- **[GL\_FALSE](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#139%2C9)** **(normalized)**: 是否希望数据被标准化（无符号映射到 0~1或者有符号-1~1）？（通常选 FALSE）。
- **`8*sizeof(float)`** **(stride)**: 步长。即 **移动到下一个顶点的该属性** 需要跨越多少字节？（你的数组里一个顶点有 3位置+3颜色+2纹理 = 8个 float）。
- **`(void*)0`** **(pointer/offset)**: 偏移量。该属性在当前顶点的起点距离首字节有多远？（位置在最前面，所以偏移是 0；后面的颜色偏移是 `3*sizeof(float)`，纹理坐标偏移是 `6*sizeof(float)`）。

> **关键机制：** 当调用这个函数时，它会自动把 **当前绑定在 [GL\_ARRAY\_BUFFER](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#857%2C9) 上的 VBO** 记录到当前绑定的 [VAO](file:///e%3A/workspace/LearnOpenGL/src/My04_load_texture/main.cpp#72%2C18) 中。

2\. [glEnableVertexAttribArray](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3371%2C9) （开启通道）

```glsl
glEnableVertexAttribArray(0);
```
- 尽管用 [glVertexAttribPointer](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3605%2C9) 配置并链接好了 0 号槽位的数据格式，但 **OpenGL 默认情况下所有的顶点属性通道都是关闭的 (Disabled)** 。
- 如果不调用 [glEnableVertexAttribArray(0)](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3371%2C9) ，那么 Shader 里 `location = 0` 的变量将无法接收到 VBO 里的数据（通常会得到默认的 (0,0,0,1)）。
- 传入的参数 `0` 就是刚才配置的通道索引号，必须一一对应。

## VAO

**VAO (Vertex Array Object，顶点数组对象)** 是 OpenGL 中的一个“配置录制器”。它的核心作用是 **存储顶点属性的所有状态配置** 。

在没有 VAO 的时代，如果想画一个物体，每一帧都要重复以下动作：

- 绑定 VBO
- 设置 [glVertexAttribPointer](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3605%2C9) (告诉 OpenGL 数据格式)
- 设置 [glEnableVertexAttribArray](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3371%2C9) (开启通道)
- 如果有索引，还得绑定 EBO

如果场景中有 1000 个不同的物体，CPU 每秒要调用数万次这些函数，这会产生巨大的性能开销。

当绑定一个 VAO 后，它会自动“录制”接下来的以下操作：

- **所有的** **[glVertexAttribPointer](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3605%2C9)** **调用** （包括它们关联的 VBO）。
- **所有的** **[glEnableVertexAttribArray](file:///e%3A/workspace/LearnOpenGL/src/My04_load_texture/main.cpp#87%2C5)** **调用** 。
- **当前的** **[GL\_ELEMENT\_ARRAY\_BUFFER](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#858%2C9)** **绑定状态** （即 EBO/IBO）。

> **注意** ：VAO **不保存** [GL\_ARRAY\_BUFFER](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#857%2C9) 的绑定状态，它只保存 [glVertexAttribPointer](file:///e%3A/workspace/LearnOpenGL/include/glad/glad.h#3605%2C9) 执行时那个瞬间被关联进去的 VBO。

```glsl
// ..:: 初始化代码（只运行一次 (除非你的物体频繁改变)） :: ..
// 1. 生成并绑定VAO
unsigned int VAO;
glGenVertexArrays(1, &VAO);
glBindVertexArray(VAO);
// 2. 把顶点数组复制到缓冲中供OpenGL使用
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
// 3. 设置顶点属性指针
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

[...]

// ..:: 绘制代码（渲染循环中） :: ..
// 4. 绘制物体
glUseProgram(shaderProgram);
glBindVertexArray(VAO);
someOpenGLFunctionThatDrawsOurTriangle();
```

## glDrawArrays

按照当前 VAO 中配置的顶点规则，从当前绑定的 VBO 序列中按顺序提取顶点并渲染。

```glsl
glDrawArrays(GLenum mode, GLint first, GLsizei count);
```
- **`mode`**: 告诉 OpenGL 以什么 [拓扑](https://zhida.zhihu.com/search?content_id=271958155&content_type=Article&match_order=1&q=%E6%8B%93%E6%89%91&zhida_source=entity) 结构画图。
	- `GL_TRIANGLES`：每 3 个顶点组成一个独立的三角形。
	- `GL_TRIANGLE_STRIP`：每增加 1 个顶点都与前两个顶点组成一个新三角形。
	- `GL_POINTS`：只把每个顶点画成一个点。
	- `GL_LINES`：每 2 个顶点连成一条线。
- **`first`**: 从顶点数组的哪个索引（第几个顶点）开始画？（通常是 `0`）。
- **`count`**: **一共要画多少个顶点？** 。

GPU 就像吃面条一样，从 VBO 头部开始，第 0, 1, 2 个顶点画第一个三角形，第 3, 4, 5 个画第二个。

- **缺点** ：如果两个三角形共用一个顶点，你必须在 VBO 里重复写两次这个点。

## EBO

**EBO (Element Buffer Object，索引缓冲对象)** ，也被称为 **IBO (Index Buffer Object)** ，是 OpenGL 中用于实现 **顶点复用** 的核心机制。

当几何体非常复杂（如一个有数万个三角面的 3D 模型）时，大量顶点是共用的。使用 EBO 可以大幅减少显存占用，并减轻显卡传输数据的负担。

1.定义顶点数据

```glsl
unsigned int indices[] = {
    0, 1, 3, // 第一个三角形（使用第0, 1, 3号顶点）
    1, 2, 3  // 第二个三角形（使用第1, 2, 3号顶点）
};
```

2.生成EBO

```glsl
unsigned int EBO;
glGenBuffers(1, &EBO);
```

3.绑定

```glsl
// 特别注意这里的目标是 GL_ELEMENT_ARRAY_BUFFER
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, EBO);
```

4.传输数据

```glsl
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices, GL_STATIC_DRAW);
```

## glDrawElements

glDrawElements 是 OpenGL 中使用索引缓冲 (EBO) 进行绘制的指令。与 glDrawArrays 不同，它不是按顺序提取顶点，而是 **根据索引列表”点名”** 去 VBO 里抓取对应的顶点。

```glsl
glDrawElements(GLenum mode, GLsizei count, GLenum type, const GLvoid *indices);
//glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0);
```
- **`mode`** ：绘制拓扑模式（与 `glDrawArrays` 相同）。
	- `GL_TRIANGLES`：每 3 个索引组成一个独立三角形。
	- `GL_TRIANGLE_STRIP`、`GL_LINES` 等。
- **`count`** ： **索引的总个数** （不是顶点个数）。在示例代码中是 `6`（因为索引数组 `indices[]` 里有 6 个数字）。
- **`type`** ：索引数据的数据类型。
	- `GL_UNSIGNED_INT`：每个索引是 4 字节的无符号整数（适合大模型）。
	- `GL_UNSIGNED_SHORT`：每个索引是 2 字节（适合小到中等规模模型，节省带宽）。
	- `GL_UNSIGNED_BYTE`：每个索引是 1 字节（只适合顶点数 < 256 的情况）。
- **`indices`** ：索引缓冲中的 **字节偏移量** （通常是 `0`，表示从 EBO 的头部开始读取）。(**注意** ：这个参数 **不是你的 CPU 内存里的索引数组指针** 。由于数据已经在 EBO（GPU 显存）中，这里只需要传入显存中的偏移量。)

**关键注意事项**

- **EBO 必须在 VAO 录制时绑定** ：确保在调用绘制指令前，你的 VAO 已经记住了 EBO 的绑定关系。
- **索引类型要匹配** ：如果你的索引数组是 `unsigned short`，第三个参数必须是 `GL_UNSIGNED_SHORT`，否则 GPU 会按错误的步长读取数据。
- **偏移量** ：最后一个参数如果是 `0`，表示从 EBO 起始处开始读；如果想跳过前面的索引，可以传入字节偏移（如 `12` 表示跳过前 3 个 `GL_UNSIGNED_INT`）。

## glPolygonMode

**`glPolygonMode`** 是 OpenGL 中控制 **多边形渲染方式** 的函数。它决定了你的三角形、四边形等多边形在屏幕上是以什么样貌显示的。

```glsl
glPolygonMode(GLenum face, GLenum mode);
```
- **`face`** ：指定作用于多边形的哪一面。
	- `GL_FRONT`：仅作用于正面（背对摄像机的三角形）。
	- `GL_BACK`：仅作用于背面（面向摄像机的三角形）。
	- `GL_FRONT_AND_BACK`： **两面都作用** （最常见）。
- **`mode`** ：指定渲染模式。
	- `GL_FILL`： **填充模式** （默认）。将多边形内部全部填充（用当前颜色或纹理）。
	- `GL_LINE`： **线框模式** 。只画多边形的边线（骨架），内部透明。
	- `GL_POINT`： **点模式** 。只画多边形的顶点（会显示成点）。

**调试 3D 模型**

在开发阶段，经常需要查看模型的网格结构是否正确：

```glsl
// 线框模式：快速查看模型构成
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE);
glDrawElements(...);

// 恢复正常填充模式
glPolygonMode(GL_FRONT_AND_BACK, GL_FILL);
```

混合两种效果（同时看边线和填充）

```glsl
// 第一遍：画实心多边形
glPolygonMode(GL_FRONT_AND_BACK, GL_FILL);
glDrawElements(...);

// 第二遍：在相同位置画边线（需要轻微 Z 偏移避免 Z-Fighting）
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE);
glPolygonOffset(1.0, 1.0); // 向后推一点
glDrawElements(...);
```

## 着色器和着色器程序

### 着色器 (Shader)

**着色器是一段运行在 GPU 上的小程序** ，专门处理图形渲染管线中的特定阶段。

常见的着色器类型：

- **顶点着色器 (Vertex Shader)** ：处理每个顶点的位置、法线等。
- **片段着色器 (Fragment Shader)** ：处理每个像素的颜色、纹理采样等。
- **几何着色器 (Geometry Shader)** ：处理图元（三角形、线段）的生成。
- **[计算着色器](https://zhida.zhihu.com/search?content_id=271958155&content_type=Article&match_order=1&q=%E8%AE%A1%E7%AE%97%E7%9D%80%E8%89%B2%E5%99%A8&zhida_source=entity) (Compute Shader)** ：通用计算（不属于标准渲染管线）。

OpenGL的着色器是使用一种叫GLSL(OpenGL Shading Language)的类C语言写成的。GLSL是为图形计算量身定制的，它包含一些针对向量和矩阵操作的有用特性。

着色器的开头总是要声明版本，接着是输入和输出变量、uniform和main函数。每个着色器的入口点都是main函数，在这个函数中我们处理所有的输入变量，并将结果输出到输出变量中。

一个典型的着色器有下面的结构：

```glsl
#version version_number
in type in_variable_name;
in type in_variable_name;

out type out_variable_name;

uniform type uniform_name;

void main()
{
  // 处理输入并进行一些图形操作
  ...
  // 输出处理过的结果到输出变量
  out_variable_name = weird_stuff_we_processed;
}
```

**着色器用法**

1.我们暂时将顶点着色器的源代码硬编码在代码文件顶部的C风格字符串中：

```glsl
const char *vertexShaderSource = "#version 330 core\n"
    "layout (location = 0) in vec3 aPos;\n"
    "void main()\n"
    "{\n"
    "   gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);\n"
    "}\0";
```

2.创建着色器对象：

```glsl
unsigned int vertexShader;
//我们正在创建一个顶点着色器，传递的参数是GL_VERTEX_SHADER。
vertexShader = glCreateShader(GL_VERTEX_SHADER);
```

参数：

```glsl
GLuint glCreateShader(GLenum shaderType);
```
- `GL_VERTEX_SHADER`：创建顶点着色器
- `GL_FRAGMENT_SHADER`：创建片段着色器
- `GL_GEOMETRY_SHADER`：创建几何着色器
- `GL_COMPUTE_SHADER`：创建计算着色器

3.把着色器源码附加到着色器对象上

```glsl
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
```

参数：

```glsl
void glShaderSource(GLuint shader, GLsizei count, const GLchar *const *string, const GLint *length);
```
- `**shader**`：着色器 ID（通常来自 `glCreateShader`）
- **`count`** ：后续字符串的个数（通常是 1）
- `**string**`：指向字符串指针数组的指针
	- 如果 `count=1`，这就是一个指向单个字符串的指针
	- 如果 `count=3`，可以传 3 个不同的字符串片段（会自动拼接）
- **`length`** ：指向长度数组（通常传 `nullptr` 表示字符串以 `\0` 结尾）

4.编译着色器

```glsl
glCompileShader(vertexShader);
```

5.错误检查

```glsl
int success;
char infoLog[512];
glGetShaderiv(vertexShader, GL_COMPILE_STATUS, &success);

if (!success) {
    glGetShaderInfoLog(vertexShader, 512, nullptr, infoLog);
    std::cout << "Vertex Shader Compilation Failed:\n" << infoLog << std::endl;
}
```

完整流程如下

```
glCreateShader(GL_VERTEX_SHADER)
        ↓ (返回 ID，例如 12)
[着色器对象 12]（空）
        ↓
glShaderSource(12, 1, &source, nullptr)
        ↓
[着色器对象 12]（含 GLSL 源代码）
        ↓
glCompileShader(12)
        ↓
[着色器对象 12]（编译成 GPU 二进制）
        ↓
glGetShaderiv(12, GL_COMPILE_STATUS, &success)
        ↓
成功 ✅ 或 失败 ❌
```

### 着色器程序

**着色器程序是多个着色器的组合体** ，是一个 **完整的可执行单元** 。

在渲染前，你需要：

- 编译多个着色器（顶点着色器 + 片段着色器 + 可选的其他着色器）。
- 将它们 **链接（Link）** 到一个程序对象中。
- 通过 `glUseProgram()` 激活这个程序。

1.创建着色器程序

```glsl
unsigned int shaderProgram;
shaderProgram = glCreateProgram();
```

2.将 **编译后的** 着色器附加到程序

```glsl
glAttachShader(shaderProgram, vertexShader);
glAttachShader(shaderProgram, fragmentShader);
```

3.链接程序

```glsl
glLinkProgram(shaderProgram);
```

4.删除已链接的着色器对象（不再需要）

```glsl
glDeleteShader(vertexShader);
glDeleteShader(fragmentShader);
```

5.激活程序

```glsl
glUseProgram(shaderProgram);
```

### 输入与输出

**GLSL 中的输入输出** 是着色器之间进行 **数据交流** 的核心机制。由于 OpenGL 的渲染管线是一个 **多阶段流水线** ，每个着色器阶段必须通过明确定义的`in`和`out`变量来接力传数据。

```
CPU 应用程序
    ↓ (顶点属性：glVertexAttribPointer)
顶点着色器 (Vertex Shader)
    ↓ (out 变量自动插值)
光栅化阶段 (Rasterization)
    ↓ (插值后的数据)
片段着色器 (Fragment Shader)
    ↓ (最终的 vec4 颜色输出)
屏幕帧缓冲
```

每一段连接都依赖于 **名字和类型完全相同** 的`in`/`out`变量对。

**顶点着色器的输入 (特殊情况)**

顶点着色器的输入来自 **CPU 的顶点数据** ，而不是前一个着色器。因此它需要使用 `layout (location = ...)` 来告诉 OpenGL 这个输入来自哪个顶点属性槽位。

```glsl
#version 330 core
// 这个 layout(location = 0) 对应你 C++ 代码中的 glVertexAttribPointer(0, ...)
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec3 aColor;

// 输出给片段着色器
out vec3 ourColor;

void main()
{
    gl_Position = vec4(aPos, 1.0);
    ourColor = aColor; // 把颜色传给下一阶段
}
```

对应的 C++ 代码（声明与配置）：

```glsl
// 位置属性（location 0）
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 6*sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// 颜色属性（location 1）
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 6*sizeof(float), (void*)(3*sizeof(float)));
glEnableVertexAttribArray(1);
```

**片段着色器的输出（必须有颜色）**

片段着色器是可视化管线的 **最后一站** 。它必须输出一个 `vec4` 颜色值（RGBA），否则 OpenGL 无法决定像素应该是什么颜色。

```glsl
#version 330 core
in vec2 TexCoords; // 从顶点着色器接收纹理坐标
uniform sampler2D ourTexture;

out vec4 FragColor; // 必须有！

void main()
{
    // 采样纹理并输出
    FragColor = texture(ourTexture, TexCoords);
    
    // 如果没有这行输出，物体会显示为黑色（或未定义颜色）
}
```

**常见的数据传递方案**

| 数据类型 | 顶点着色器 | 传递方式 | 片段着色器 | 用途 |
| --- | --- | --- | --- | --- |
| 位置 | layout(location=0) in vec3 aPos | 直接用于 gl\_Position | — | 定位顶点 |
| 纹理坐标 | layout(location=1) in vec2 aTexCoords | out vec2 TexCoords | in vec2 TexCoords | 采样纹理 |
| 颜色 | layout(location=2) in vec3 aColor | out vec3 vertexColor | in vec3 vertexColor | 着色 |
| 法线 | layout(location=3) in vec3 aNormal | out vec3 Normal | in vec3 Normal | 光照计算 |

**GLSL 输入输出的核心规则：**

1. **顶点着色器** 使用 `layout (location = n) in` 从 CPU 接收顶点数据。
2. 顶点着色器使用 `out` 向下一阶段输出。
3. 光栅化器 **自动插值** 这些 `out` 变量。
4. **片段着色器** 用 `in` 接收插值后的数据。
5. 片段着色器必须输出 `out vec4 FragColor` 作为最终颜色。
6. **名字 + 类型相同** 是链接的必要条件。

### Uniform变量

**Uniform** 是 OpenGL 中从 **CPU 向 GPU（着色器）传递数据** 的最重要机制之一。它和和顶点属性有些不同。

**Uniform 的核心特性**

- **全局性** ：在整个着色器程序内，所有着色器阶段都可以访问（如果声明的话）。
- **持久化** ：一旦设置，会保持该值直到被重新设置或程序销毁。
- **常量性** ：在单个 Draw Call 期间，uniform 的值对所有顶点/片段都 **相同** 。

**对比：Uniform vs Vertex Attribute vs Varying**

| 特性 | Uniform | Vertex Attribute | Varying/In-Out |
| --- | --- | --- | --- |
| 数据来源 | CPU（全局） | CPU（每顶点） | 着色器间传递 |
| 作用范围 | 整个着色器程序 | 单个顶点 | 一条管线中 |
| 在一个 Draw Call 中 | 所有顶点/片段相同 | 每个顶点不同 | 光栅化后插值 |
| 例子 | 变换矩阵、光照参数、时间 | 位置、法线、纹理坐标 | 法线贴图的插值法线 |

**在 GLSL 中声明 Uniform**

```glsl
#version 330 core

// 声明各种类型的 uniform
uniform vec3 ourColor;           // 向量
uniform float time;              // 浮点数
uniform mat4 transform;          // 矩阵
uniform sampler2D ourTexture;    // 纹理采样器
uniform int mode;                // 整数

out vec4 FragColor;

void main()
{
    // 在着色器中直接使用
    FragColor = vec4(ourColor, 1.0) * texture(ourTexture, vec2(0.5));
}
```

**CPU 端设置 Uniform**

要从 C++ 中设置 uniform，需要两个步骤：

步骤 1：激活着色器程序

```glsl
glUseProgram(shaderID)
```

步骤 2：获取 Uniform 位置 + 设置值

```glsl
// 获取 uniform 在程序中的位置
GLint colorLoc = glGetUniformLocation(shaderID, "ourColor");

// 设置值（glUniform1i 表示 1 个 int）
glUniform1i(colorLoc, 5);
```

## 高级数据、GLSL

### 部分更新缓冲区

```glsl
void glBufferSubData(
    GLenum target,        // 缓冲区绑定点，如 GL_ARRAY_BUFFER
    GLintptr offset,      // 从缓冲区起始处的字节偏移量
    GLsizeiptr size,      // 要写入的数据字节数
    const void *data      // 指向 CPU 端源数据的指针
);
```
- 不必每次都用 `glBufferData` 重新分配整个缓冲区
- 可以只更新缓冲区中某一偏移量处的数据片段：
- 前提是缓冲区已经通过 `glBufferData` 分配好了空间

### 映射缓冲区

```glsl
void* glMapBuffer(
    GLenum target,        // 缓冲区绑定点，如 GL_ARRAY_BUFFER
    GLenum access         // 访问权限：GL_READ_ONLY / GL_WRITE_ONLY / GL_READ_WRITE
);
// 返回：映射到 CPU 地址空间的指针，失败返回 nullptr
GLboolean glUnmapBuffer(
    GLenum target         // 与 glMapBuffer 对应的缓冲区绑定点
);
// 返回：GL_TRUE 表示成功，GL_FALSE 表示数据损坏（需重新上传数据）

float data[] = {
  0.5f, 1.0f, -0.35f
  ...
};
glBindBuffer(GL_ARRAY_BUFFER, buffer);
// 获取指针
void *ptr = glMapBuffer(GL_ARRAY_BUFFER, GL_WRITE_ONLY);
// 复制数据到内存
memcpy(ptr, data, sizeof(data));
// 记得告诉OpenGL我们不再需要这个指针了
glUnmapBuffer(GL_ARRAY_BUFFER);
```
- 将缓冲区对象的内存映射到 CPU 侧的指针，直接写入：
- 适合从文件读取大量数据后直接写入 GPU，无需中间 CPU 内存拷贝

### GPU 端缓冲区之间复制数据

```glsl
void glCopyBufferSubData(
     GLenum readTarget,     //源缓冲区绑定点
     GLenum writeTarget,    //目标缓冲区绑定点                     
     GLintptr readOffset,   //源缓冲区的读取偏移（字节）
     GLintptr writeOffset,  //目标缓冲区的写入偏移（字节）
     GLsizeiptr size        //复制的字节数
);
```

若源和目标是同一个缓冲区，需将它们分别绑定到 `GL_COPY_READ_BUFFER` 和 `GL_COPY_WRITE_BUFFER` 以避免冲突：

```glsl
glBindBuffer(GL_COPY_READ_BUFFER,  srcVBO);
glBindBuffer(GL_COPY_WRITE_BUFFER, dstVBO);

// 从 src 偏移 0 处拷贝 sizeof(data) 字节到 dst 偏移 0
glCopyBufferSubData(GL_COPY_READ_BUFFER, GL_COPY_WRITE_BUFFER,0, 0, sizeof(data));
```

### GLSL内建变量

**顶点着色器 (Vertex Shader) 变量**

1\. `gl_Position` (输出, `vec4`)

- **作用** ：顶点着色器 **必须** 写入的变量，用于存储顶点最终的 **裁剪空间（Clip Space）坐标** 。
- **说明** ：写入后，OpenGL 会在后台自动对其执行透视除法（除以 w *w* 分量）将其转化为标准化设备坐标 (NDC)，范围通常为 \[−1,1\]，然后映射到屏幕坐标。

2\. `gl_PointSize` (输出, `float`)

- **作用** ：设置当前顶点被渲染为点图元（`GL_POINTS`）时的 **像素大小** 。
- **说明** ：这允许在顶点着色器中动态调整点的大小（例如根据距离相机的远近实现粒子衰减）。要在宿主程序中生效，需提前调用 `glEnable(GL_PROGRAM_POINT_SIZE)`。

3\. `gl_VertexID` (输入, `int`)

- **作用** ：当前正在处理的 **顶点的索引 ID** 。
- **说明** ：如果使用 `glDrawElements`（索引绘制），它表示元素缓冲区 (EBO) 中的索引值；如果使用 `glDrawArrays`，它表示该顶点在顶点数组中的隐式顺序编号。常用于无缓冲渲染（Bufferless Rendering）或基于 ID 生成特殊效果。

**片段着色器 (Fragment Shader) 变量**

4\. `gl_FragCoord` (输入, `vec4`)

- **作用** ：当前片段的 **窗口/屏幕空间坐标** 。
- **说明** ：
	- `x` 和 `y`：片段在屏幕上的确切像素坐标（比如屏幕中心可能是 (400.5,300.5)）。
	- `z`：片段的相对深度值（范围 \[0.0,1.0\]），也就是深度缓冲中将要存储或比较的值。
	- `w`： [透视投影](https://zhida.zhihu.com/search?content_id=271958155&content_type=Article&match_order=1&q=%E9%80%8F%E8%A7%86%E6%8A%95%E5%BD%B1&zhida_source=entity) 中 1/w的结果。
	- 常用于实现基于屏幕位置的效果（如分屏渲染、屏幕空间环境光遮蔽 SSAO）。

5\. `gl_FrontFacing` (输入, `bool`)

- **作用** ：判断当前片段是否属于 **正面图元** 。
- **说明** ：OpenGL 根据顶点的环绕顺序（默认逆时针为正面）来决定面朝向。如果片段属于正面多边形，值为 `true`，否则为 `false`。常用于实现双面材质或双面光照（无视背面剔除时）。

6\. `gl_FragDepth` (输出, `float`)

- **作用** ：允许在片段着色器中 **手动修改片段的深度值** 。
- **说明** ：如果不写入此变量，OpenGL 会默认使用 `gl_FragCoord.z` 作为片段深度。如果写入，将覆盖默认行为。
- **性能** ：只要在片段着色器中写入了 `gl_FragDepth`，大多数现代 GPU 会 **自动禁用提前深度测试（Early Depth Testing）** 。因为 GPU 无法在执行片段着色器之前预知最终深度，这可能会导致显著的性能下降。如果可能，尽量避免使用或结合 `gl_FragDepth` 的布局限定符（如 `layout (depth_greater)`）来缓解性能惩罚。

### 接口块

接口块是 GLSL 中用于组织着色器阶段之间传递数据的语法结构，类似 C 的`struct`，用`in`/`out`修饰，在顶点→片段着色器间传递一组变量，块名必须匹配。

vs:

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec2 aTexCoords;

uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;

out VS_OUT
{
    vec2 TexCoords;
} vs_out;

void main()
{
    gl_Position = projection * view * model * vec4(aPos, 1.0);    
    vs_out.TexCoords = aTexCoords;
}
```

ps:

```glsl
#version 330 core
out vec4 FragColor;

in VS_OUT
{
    vec2 TexCoords;
} fs_in;

uniform sampler2D texture;

void main()
{             
    FragColor = texture(texture, fs_in.TexCoords);   
}
```

只要两个接口块的名字一样，它们对应的输入和输出将会匹配起来。

### Uniform缓冲对象

**Uniform 缓冲对象 (Uniform Buffer Object, 简称 UBO)** 是 OpenGL 中用来存储和共享多个 Shader 之间公共 uniform 数据的一种缓冲机制。

UBO 允许把全局共用的变量（如相机矩阵、光照参数、时间变量）打包放进一个独立的 GPU 内存块中。

- 只需要往这个缓冲里更新一次数据。
- 所有需要这些数据的 Shader 都去链接这同一块内存。
- 极大地减少了 CPU 调用 OpenGL API 的开销。

**Uniform块布局**

在 OpenGL 中，Uniform Buffer Object (UBO) 的数据布局由 **块布局（Block Layout）** 规则决定，控制 GPU 如何在内存中排列结构体成员。

**1.布局限定符**

常见布局有三种：

| 布局 | 说明 |
| --- | --- |
| shared | 默认，编译器可优化，CPU 端无法预知偏移量 |
| packed | 最小化内存，不能在着色器间共享 |
| std140 | 标准化规则，CPU/GPU 偏移完全可预测 |

**2.std140 对齐规则**

这是最常用的布局，规则如下：

| 类型 | 对齐字节数 |
| --- | --- |
| float, int, bool | 4 字节 |
| vec2 | 8 字节 |
| vec3 | 16 字节（重要！） |
| vec4 | 16 字节 |
| mat4 | 16 字节（4 个 vec4） |
| 结构体 | 成员中最大对齐，向上取整到 16 |
| 数组元素 | 每个元素对齐到 16 字节 |

```glsl
layout (std140) uniform ExampleBlock
{
                     // 基准对齐量       // 对齐偏移量
    float value;     // 4               // 0 
    vec3 vector;     // 16              // 16  (必须是16的倍数，所以 4->16)
    mat4 matrix;     // 16              // 32  (列 0)
                     // 16              // 48  (列 1)
                     // 16              // 64  (列 2)
                     // 16              // 80  (列 3)
    float values[3]; // 16              // 96  (values[0])
                     // 16              // 112 (values[1])
                     // 16              // 128 (values[2])
    bool boolean;    // 4               // 144
    int integer;     // 4               // 148
};
```

因为vec3在gpu内部其实是vec4闲置第四个分量，所以对齐16字节

数组每个元素也独占 16 字节，因为数组元素在 shader 里可以被 **动态索引** ：

```glsl
float v = values[i]; // i 是运行时变量
```

硬件要支持动态索引，每个元素必须在 **固定步长** 的位置，步长最小单位就是一个寄存器槽（16 字节），否则`base + i * stride`的寻址就无法用简单硬件实现。

**Uniform缓冲对象的使用**

**1\. GLSL 端声明 Uniform 块**

```glsl
layout (std140) uniform Matrices {
    mat4 projection;
    mat4 view;
};
```

多个 shader 声明 **同名的 uniform 块** ，之后可以共享同一份数据。

**2\. 获取块索引，绑定到绑定点**

![](https://pica.zhimg.com/v2-a2e99517b19d0a75afe8a260c8a1c03c_r.jpg)

```glsl
// 获取每个 shader 里 "Matrices" 块的索引
unsigned int uniformBlockIndexRed = glGetUniformBlockIndex(shaderRed.ID, "Matrices");

// 把每个 shader 的 Matrices 块都绑定到 绑定点 0
glUniformBlockBinding(shaderRed.ID, uniformBlockIndexRed, 0);
glUniformBlockBinding(shaderGreen.ID, uniformBlockIndexGreen, 0);
// ...
```

**绑定点（Binding Point）** 是一个全局插槽，类似 USB 接口：

```glsl
shader A  的 Matrices 块 ──┐
shader B  的 Matrices 块 ──┼──→  绑定点 0  ←──  UBO
shader C  的 Matrices 块 ──┘
```

**3\. 创建 UBO，分配显存**

```glsl
unsigned int uboMatrices;
glGenBuffers(1, &uboMatrices);
glBindBuffer(GL_UNIFORM_BUFFER, uboMatrices);
glBufferData(GL_UNIFORM_BUFFER, 2 * sizeof(glm::mat4), NULL, GL_STATIC_DRAW);
//                               ↑ 两个 mat4 = 128 字节，先不传数据
glBindBuffer(GL_UNIFORM_BUFFER, 0);
```

**4\. 把 UBO 挂到绑定点**

```glsl
glBindBufferRange(GL_UNIFORM_BUFFER, 0, uboMatrices, 0, 2 * sizeof(glm::mat4));
//                                   ↑  ↑            ↑  ↑
//                              绑定点  UBO对象    偏移  大小
```

**5\. 写入数据**

```glsl
// 只写一次 projection（不变）
glBindBuffer(GL_UNIFORM_BUFFER, uboMatrices);
glBufferSubData(GL_UNIFORM_BUFFER, 0, sizeof(glm::mat4), glm::value_ptr(projection));
//                                  ↑ 偏移0，写 projection

// 每帧更新 view
glBufferSubData(GL_UNIFORM_BUFFER, sizeof(glm::mat4), sizeof(glm::mat4), glm::value_ptr(view));
//                                  ↑ 偏移64，写 view
```

**对比普通 uniform 的优势**

|  | 普通 uniform | UBO |
| --- | --- | --- |
| 4个 shader 用同一个矩阵 | 每个 shader 各调用一次 glUniformMatrix4fv | 只写一次 UBO，全部 shader 共享 |
| 数据位置 | 每个 shader 各自存一份 | 显存中只有一份 |
| draw call 开销 | 每次切换 shader 要重新传 | 不需要 |

**整体结构图**

```glsl
CPU 显存(UBO uboMatrices):
┌─────────────────────────────────┐
│ offset  0: mat4 projection (64B)│
│ offset 64: mat4 view       (64B)│
└─────────────────────────────────┘
            ↑ glBufferSubData 写入
            
        绑定点 0
            ↑ glBindBufferRange 挂载
            
  ↙         ↓         ↘
shaderRed  shaderGreen  shaderBlue
(各自用 glUniformBlockBinding 连到绑定点 0)
```

## 纹理

### 纹理环绕方式、过滤

**`glTexParameter*`系列函数** 用于配置纹理的 **采样行为**——决定纹理如何被采样和使用。

```glsl
void glTexParameteri(GLenum target, GLenum pname, GLint param);
void glTexParameterf(GLenum target, GLenum pname, GLfloat param);
void glTexParameteriv(GLenum target, GLenum pname, const GLint *params);
void glTexParameterfv(GLenum target, GLenum pname, const GLfloat *params);
```

**target：纹理目标**

- `GL_TEXTURE_2D`：2D 纹理（最常用）
- `GL_TEXTURE_1D`：1D 纹理
- `GL_TEXTURE_3D`：3D 纹理
- `GL_TEXTURE_CUBE_MAP`：立方体贴图

**pname + param：配置参数对**

主要配置参数

| 参数 | 说明 | 可选值 | 默认值 |
| --- | --- | --- | --- |
| GL\_TEXTURE\_WRAP\_S | 水平方向（U）超出 \[0,1\] 时的处理 | GL\_REPEAT, GL\_CLAMP\_TO\_EDGE, GL\_MIRRORED\_REPEAT | GL\_REPEAT |
| GL\_TEXTURE\_WRAP\_T | 竖直方向（V）超出 \[0,1\] 时的处理 | 同上 | GL\_REPEAT |
| GL\_TEXTURE\_WRAP\_R | 深度方向（W）超出 \[0,1\] 时的处理（3D） | 同上 | GL\_REPEAT |
| GL\_TEXTURE\_MIN\_FILTER | 纹理缩小时的过滤方式 | GL\_NEAREST, GL\_LINEAR, GL\_NEAREST\_MIPMAP\_NEAREST, GL\_LINEAR\_MIPMAP\_LINEAR 等 | GL\_NEAREST\_MIPMAP\_LINEAR |
| GL\_TEXTURE\_MAG\_FILTER | 纹理放大时的过滤方式 | GL\_NEAREST, GL\_LINEAR | GL\_LINEAR |
| GL\_TEXTURE\_LOD\_BIAS | Mipmap 级别偏移 | 浮点数 | 0.0 |

示例

```glsl
glBindTexture(GL_TEXTURE_2D, texture);

// ========== 使用 glTexParameteri ==========
// 环绕模式
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_BORDER);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_BORDER);

// 过滤模式
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);

// ========== 使用 glTexParameterfv ==========
// 边界颜色（4 个浮点数：RGBA）
float borderColor[] = {1.0f, 1.0f, 0.0f, 1.0f};  // 黄色边界
glTexParameterfv(GL_TEXTURE_2D, GL_TEXTURE_BORDER_COLOR, borderColor);

// ========== 使用 glTexParameterf ==========
// LOD 偏移（单个浮点数）
glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_LOD_BIAS, -0.5f);

glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, data);
glGenerateMipmap(GL_TEXTURE_2D);
```

### 纹理单元

**纹理单元（Texture Unit）** 是 OpenGL 中 **连接纹理对象和着色器采样器** 的桥梁

纹理单元是 **GPU 中的物理槽位** ，每个单元可以绑定一个纹理对象，然后着色器可以从这个单元中采样纹理。

```
GPU 的纹理单元：
┌────────────────┐
│ Texture Unit 0 │ ← 可以绑定一个纹理
└────────────────┘
│ Texture Unit 1 │ ← 可以绑定另一个纹理
└────────────────┘
│ Texture Unit 2 │ ← 可以绑定第三个纹理
└────────────────┘
    ...
│ Texture Unit N │ ← GPU 通常有 16、32 或更多个
└────────────────┘
```

**纹理单元编号**

```glsl
// 可用的纹理单元常数
GL_TEXTURE0   // 单元 0（最常用）
GL_TEXTURE1   // 单元 1
GL_TEXTURE2   // 单元 2
GL_TEXTURE3   // 单元 3
...
GL_TEXTURE15  // 单元 15（通常保证的最小数量）
GL_TEXTURE31  // 单元 31（现代 GPU 通常支持）
```

查询 GPU 支持的最大纹理单元数：

```glsl
GLint maxUnits;
glGetIntegerv(GL_MAX_TEXTURE_IMAGE_UNITS, &maxUnits);
std::cout << "Max texture units: " << maxUnits << std::endl;  // 通常是 16 或 32
```

**工作流程**

```glsl
步骤 1：激活纹理单元
┌─────────────────────────────┐
│ glActiveTexture(GL_TEXTURE0) │  ← 选择单元 0 作为工作台
└─────────────────────────────┘
            ↓
步骤 2：绑定纹理对象到这个单元
┌──────────────────────────────────┐
│ glBindTexture(GL_TEXTURE_2D, tex0) │  ← 把 tex0 放到单元 0
└──────────────────────────────────┘
            ↓
步骤 3：在着色器中关联单元编号
┌─────────────────────────────────┐
│ shader.setInt("texture1", 0);    │  ← 告诉着色器：从单元 0 采样
└─────────────────────────────────┘
            ↓
步骤 4：着色器采样
┌───────────────────────────────────────┐
│ color = texture(texture1, TexCoords);  │  ← 从单元 0 采样
└───────────────────────────────────────┘
```

### 使用纹理

1.生成纹理对象

```glsl
unsigned int texture;
glGenTextures(1, &texture);
```

2.配置纹理单元

```glsl
glActiveTexture(GL_TEXTURE0);
```

3.绑定纹理

```glsl
glBindTexture(GL_TEXTURE_2D, texture);
```

4.传递数据

```glsl
glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, data);
```

函数签名

```glsl
void glTexImage2D(
    GLenum target,           // 纹理目标
    GLint level,             // Mipmap 级别
    GLint internalformat,    // GPU 内部存储格式
    GLsizei width,           // 纹理宽度
    GLsizei height,          // 纹理高度
    GLint border,            // 边界（已弃用，传 0）
    GLenum format,           // CPU 数据格式
    GLenum type,             // CPU 数据类型
    const void *data         // 像素数据指针
);
```

`**target**`：纹理目标

```glsl
GL_TEXTURE_2D          // 2D 纹理（最常用）
GL_TEXTURE_1D          // 1D 纹理
GL_TEXTURE_3D          // 3D 纹理
GL_TEXTURE_CUBE_MAP_* // 立方体贴图的各个面
```

`**level**`：Mipmap 级别

```
0    // 基础级别（原始纹理）
1    // 第一级 Mipmap（1/2 分辨率）
2    // 第二级 Mipmap（1/4 分辨率）
...
```

通常传`0`表示加载原始纹理，glGenerateMipmap()会自动生成其他级别。

`**internalformat**`：GPU 内部存储格式（重要！）

这决定了 GPU 内部 **如何存储和压缩** 这个纹理。

```glsl
GL_RGB              // 3 字节/像素（R, G, B）
GL_RGBA             // 4 字节/像素（R, G, B, A）
GL_RED              // 1 字节/像素（仅红色通道）
GL_DEPTH_COMPONENT  // 深度纹理
GL_COMPRESSED_RGB   // GPU 压缩存储（节省显存）
```

`**width, height**`：纹理尺寸

```glsl
glTexImage2D(..., 512, 512, ...);  // 512×512 的纹理
```

`**border**`：边界（已弃用）

```glsl
0    // 始终传 0（不再使用边界）
```

`**format**`：CPU 端数据格式（重要！）

```glsl
GL_RGB        // 数据是 RGB（3 通道）
GL_RGBA       // 数据是 RGBA（4 通道）
GL_RED        // 仅红色通道
GL_BGR        // BGR 顺序（Windows 位图）
GL_BGRA       // BGRA 顺序
```

`**type**`：CPU 数据的位深度

```glsl
GL_UNSIGNED_BYTE   // 每个分量是 8 位无符号整数（0-255）
GL_FLOAT           // 每个分量是 32 位浮点数
GL_UNSIGNED_SHORT  // 每个分量是 16 位
```

`**data**`：像素数据指针

```glsl
unsigned char* data = stbi_load(...);
glTexImage2D(..., data);  // 指向加载的像素数据
```

5.生成mipmap

```glsl
glGenerateMipmap(GL_TEXTURE_2D);
```

6.告诉着色器对应的纹理单元

```glsl
//shader是封装过的着色器程序对象
shader.use();
shader.setInt("texture", 0);
```

对应的着色器:

```glsl
#version 330 core
uniform sampler2D texture;

in vec2 TexCoords;
out vec4 FragColor;

void main() {
    vec3 texColor = texture(texture, TexCoords).rgb;
    
    // 计算...
    FragColor = vec4(texColor , 1.0);
}
```

## 深度测试

深度测试（Depth Test）就是让 OpenGL 决定“哪个片元更靠近相机，应该显示在前面”。

渲染流程：

```glsl
片段着色器执行后
        ↓
深度测试：新片段深度 vs 缓冲区中已有深度
        ↓                    ↓
    通过测试               失败测试
  写入颜色+更新深度值         丢弃该片段
```

### 深度缓冲区

深度缓冲区（Depth Buffer / Z-Buffer）与颜色缓冲区等大，每个像素存储一个 **\[0.0, 1.0\]** 之间的深度值，表示该像素目前已渲染的最近片段的深度。

### 基本使用

1.开启：

`glEnable(GL_DEPTH_TEST);`

2.每帧清除深度缓冲：

`glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);`

3.设置比较函数（默认 `GL_LESS`）：

`glDepthFunc(GL_LESS);`  
含义：新片元深度 `<` 旧深度才通过。

| 参数 | 含义 |
| --- | --- |
| GL\_ALWAYS | 总是通过（相当于关闭深度测试） |
| GL\_NEVER | 总是不通过 |
| GL\_LESS | 新深度 < 已有深度时通过（默认，近处覆盖远处） |
| GL\_LEQUAL | 新深度 ≤ 已有深度时通过 |
| GL\_GREATER | 新深度 > 已有深度时通过（反向深度） |
| GL\_EQUAL | 深度相等时通过 |

4.深度写入控制

- `glDepthMask(GL_TRUE)`：允许写深度（默认）
- `glDepthMask(GL_FALSE)`：不写深度（常用于透明物体阶段）

### 深度值范围与精度

深度值最终在\[0,1\]，但透视投影下是 **非线性分布** ：靠近近平面精度高，远处精度低。

由于非线性方程与 1/z 成正比，在1.0和2.0之间的z值将会变换至1.0到0.5之间的深度值，这就是一个float提供给我们的一半精度了，这在z值很小的情况下提供了非常大的精度。在50.0和100.0之间的z值将会只占2%的float精度，这正是我们所需要的。这样的一个考虑了远近距离的方程是这样的：

![](https://pic1.zhimg.com/v2-360bef457b92bb8f40d6184690b0afc2_r.jpg)

> 默认情况下（常规透视投影 + 默认深度范围）：深度值 **越大** ，物体通常离摄像机 **越远** 。  
> 深度缓冲里一般是：近平面 →0，远平面 →1。

### 透明物体和深度测试

透明物体通常需要：

- 保持深度测试开启
- 关闭深度写入：glDepthMask(GL\_FALSE)
- 按距离从远到近排序再画（否则混合结果错）

### Z-fighting（深度冲突）

当两个面深度值非常接近时，深度缓冲精度不足，导致两面交替显示，产生闪烁效果。

**常见解决方案：**

1. 不要把两个物体放在完全相同的位置
2. 调大 near 平面（远离 0，精度提升）
3. 使用更高精度的深度缓冲（24bit → 32bit）
4. 使用 glPolygonOffset 给其中一个面加偏移

### 早期深度测试（Early-Z）

GPU 常会在片元着色前先做深度裁剪提高性能。  
但某些操作会影响 Early-Z（如在片元着色器里写 `gl_FragDepth` 或 `discard` 的复杂路径）。

## 模板测试

模板测试发生在片段着色器之后、深度测试之前（可配置为片段着色器之前），用于 **精确控制哪些片段可以被渲染** 。

**基本使用**

1.开启模板测试

```glsl
glEnable(GL_STENCIL_TEST);
```

2.定义测试函数

```glsl
glStencilFunc(GLenum func, GLint ref, GLuint mask);
// func: 比较函数，如 GL_ALWAYS、GL_EQUAL、GL_NOTEQUAL 等
// ref:  参考值
// mask: 比较时对两者都执行 AND 运算
```

测试条件：`(stencilValue & mask)  func  (ref & mask)`

func 可选值

| func | 通过条件 |
| --- | --- |
| GL\_ALWAYS | 总是通过 |
| GL\_NEVER | 总是不通过 |
| GL\_EQUAL | stencil == ref |
| GL\_NOTEQUAL | stencil!= ref |
| GL\_LESS | stencil < ref |
| GL\_LEQUAL | stencil <= ref |
| GL\_GREATER | stencil > ref |
| GL\_GEQUAL | stencil >= ref |

3.设置写入Mask

```glsl
glStencilMask(0xFF);  // 允许写入模板缓冲（每一位都可写）
glStencilMask(0x00);  // 禁止写入模板缓冲（只读）
```

4.定义测试结果后的操作

```glsl
glStencilOp(GLenum sfail, GLenum dpfail, GLenum dppass);
// sfail:  模板测试失败时的操作
// dpfail: 模板通过但深度测试失败时的操作
// dppass: 两者都通过时的操作
```

可选操作值

| 操作 | 含义 |
| --- | --- |
| GL\_KEEP | 保持当前模板值不变（默认） |
| GL\_ZERO | 将模板值设为 0 |
| GL\_REPLACE | 将模板值设为 glStencilFunc 中的 ref |
| GL\_INCR | 模板值 +1（上限钳制到最大值） |
| GL\_INCR\_WRAP | 模板值 +1（超过最大值则回绕到 0） |
| GL\_DECR | 模板值 -1（下限钳制到 0） |
| GL\_DECR\_WRAP | 模板值 -1（低于 0 则回绕到最大值） |
| GL\_INVERT | 按位取反 |

## 透明物体渲染

|  | discard | 混合 glBlend |
| --- | --- | --- |
| 适用场景 | 完全透明 / 完全不透明（草、树叶、镂空贴图） | 半透明（玻璃、烟雾） |
| 深度写入 | 丢弃的片段不写深度，保留的正常写入 | 需要手动控制（glDepthMask） |
| 排序要求 | 不需要从远到近排序 | 需要从远到近排序 |
| 性能 | 阻止 Early-Z 优化（有 discard 时 GPU 不能提前深度测试） | 正常 |

### 丢弃片段

`discard`是 GLSL 片段着色器中的一条语句，执行后 **立即终止当前片段的处理** ，该片段不会写入颜色缓冲，也不会更新深度/模板缓冲，就好像这个片段从未存在过。

```glsl
// fragment.glsl
uniform sampler2D texture1;
in vec2 TexCoords;
out vec4 FragColor;

void main() {
    vec4 texColor = texture(texture1, TexCoords);
    
    if (texColor.a < 0.1)  // alpha 太小，直接丢弃
        discard;
    
    FragColor = texColor;
}
```

### 混合

混合发生在所有测试之后，片段通过深度测试和模板测试后，最终写入颜色缓冲之前，将新片段颜色与已有颜色按公式合并。

**开启与公式**

```glsl
glEnable(GL_BLEND);
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
```

混合公式：

| 变量 | 含义 |
| --- | --- |
| Csrc | 新片段的颜色（来自片段着色器） |
| Cdst | 已在缓冲区中的颜色 |
| Fsrc | 源混合因子 |
| Fdst | 目标混合因子 |

`glBlendFunc` 常用因子

```glsl
glBlendFunc(GLenum sfactor, GLenum dfactor);
```

| 因子 | 值 |
| --- | --- |
| GL\_ZERO | 0 |
| GL\_ONE | 1 |
| GL\_SRC\_ALPHA | 源 alpha |
| GL\_ONE\_MINUS\_SRC\_ALPHA | 1 - 源 alpha |
| GL\_DST\_ALPHA | 目标 alpha |
| GL\_ONE\_MINUS\_DST\_ALPHA | 1 - 目标 alpha |
| GL\_SRC\_COLOR | 源 RGB |
| GL\_DST\_COLOR | 目标 RGB |

**常见混合模式对照**

| 效果 | glBlendFunc 设置 |
| --- | --- |
| 标准半透明 | GL\_SRC\_ALPHA, GL\_ONE\_MINUS\_SRC\_ALPHA |
| 加法混合（发光/粒子） | GL\_SRC\_ALPHA, GL\_ONE |
| 乘法混合（阴影/压暗） | GL\_DST\_COLOR, GL\_ZERO |
| 预乘 alpha | GL\_ONE, GL\_ONE\_MINUS\_SRC\_ALPHA |

加法混合效果直观解释：

```
结果 = 新颜色 × alpha + 旧颜色 × 1
```

**`glBlendFuncSeparate` — 对 RGB 和 Alpha 分别设置**

```glsl
// RGB 用标准混合，Alpha 通道单独保持不变
glBlendFuncSeparate(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA, GL_ONE, GL_ZERO);
```

渲染到 FBO（帧缓冲）时常用，避免 alpha 通道被错误混合。

**`glBlendEquation` — 改变混合运算符**

默认是加法，可以改成其他运算：

```glsl
glBlendEquation(GL_FUNC_ADD);              // 默认：src + dst
glBlendEquation(GL_FUNC_SUBTRACT);         // src - dst
glBlendEquation(GL_FUNC_REVERSE_SUBTRACT); // dst - src
glBlendEquation(GL_MAX);                   // max(src, dst)
glBlendEquation(GL_MIN);                   // min(src, dst)
```

`GL_MAX`常用于光晕、粒子等发光叠加效果。

**渲染顺序**

要想让混合在多个物体上工作，我们需要最先绘制最远的物体，最后绘制最近的物体。普通不需要混合的物体仍然可以使用深度缓冲正常绘制，所以它们不需要排序。但我们仍要保证它们在绘制（排序的）透明物体之前已经绘制完毕了。当绘制一个有不透明和透明物体的场景的时候，大体的原则如下：

1. 先绘制所有不透明的物体。
2. 对所有透明的物体排序。
3. 按顺序绘制所有透明的物体。

## 面剔除

### 区分正面和反面

OpenGL 通过 **顶点绕序（Winding Order）** 来判断正背面。

渲染时，OpenGL 观察三角形的顶点在屏幕上的排列顺序：

- **逆时针（CCW, Counter-Clockwise）** → 默认为 **正面（Front Face）**
- **顺时针（CW, Clockwise）** → 默认为 **背面（Back Face）**
![](https://picx.zhimg.com/v2-3cab3015d48979715af6b9bd7c503be1_r.jpg)

绕序是相对于观察者（摄像机）来判断的。同一个三角形从正面看是 CCW，从背面看就变成 CW。例如一个立方体向外的面：从外面看顶点是逆时针 → 正面；从盒子内部看同一个面 → 变成顺时针 → 背面。

OpenGL 内部实际是用叉积计算面法向量，再与视线方向做点积：

![](https://pic2.zhimg.com/v2-26546a37ef6bf14549482d9f1cdc154f_1440w.jpg)

### 相关 API

```glsl
// 开启面剔除
glEnable(GL_CULL_FACE);

// 设置哪种绕序为正面（默认 GL_CCW）
glFrontFace(GL_CCW);  // 或 GL_CW

// 设置剔除哪个面（默认剔除背面 GL_BACK）
glCullFace(GL_BACK);  // 或 GL_FRONT / GL_FRONT_AND_BACK
```

## 帧缓冲

帧缓冲是一块 **离屏渲染目标** ，可以把渲染结果写入纹理，再用这张纹理做后处理。

一个完整的帧缓冲需要至少一个 **附件（Attachment）** ：

| 附件类型 | 作用 |
| --- | --- |
| 颜色附件 | 存储像素颜色（可以是纹理） |
| 深度附件 | 存储深度值，用于深度测试 |
| 模板附件 | 存储模板值，用于模板测试 |

附件载体有两种： **纹理对象** （可采样）和 **渲染缓冲对象 RBO** 。

|  | 纹理附件 | RBO |
| --- | --- | --- |
| 能否采样 | 能（texture()） | 不能 |
| 性能 | 稍低 | 更高（tile优化） |
| 用于颜色附件 | 需要采样时 ✓ | 不需要采样时 ✓ |
| 用于深度/模板 | 阴影贴图需要采样时 ✓ | 普通深度测试 ✓ |

你代码中：颜色用纹理（Pass2 要采样），深度 用 RBO（不需要采样）， **这是最优选择** 。

**基本使用**

1\. 创建并绑定 FBO

```glsl
unsigned int fbo;
glGenFramebuffers(1, &fbo);
glBindFramebuffer(GL_FRAMEBUFFER, fbo);
//                ↑ target，可选值：
//   GL_FRAMEBUFFER       → 同时绑定读/写目标
//   GL_READ_FRAMEBUFFER  → 只绑定为读取来源
//   GL_DRAW_FRAMEBUFFER  → 只绑定为写入目标
```

2\. 创建颜色附件（纹理）

```glsl
unsigned int texColorBuffer;
glGenTextures(1, &texColorBuffer);
glBindTexture(GL_TEXTURE_2D, texColorBuffer);
glTexImage2D(
    GL_TEXTURE_2D,   // target
    0,               // mipmap 级别，FBO 附件用 0
    GL_RGB,          // 内部格式（GPU 存储格式）
    SCR_WIDTH,       // 宽度（必须与窗口匹配，否则画面错位）
    SCR_HEIGHT,      // 高度
    0,               // border，必须为 0（历史遗留参数）
    GL_RGB,          // 数据格式
    GL_UNSIGNED_BYTE,// 数据类型
    NULL             // ← 传 NULL！不需要初始数据，GPU 分配空间即可
);
// FBO 附件纹理不需要 mipmap，不要调用 glGenerateMipmap
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
```

3\. 将纹理挂载到 FBO

```glsl
glFramebufferTexture2D(
    GL_FRAMEBUFFER,        // target
    GL_COLOR_ATTACHMENT0,  // 附件点，可选值：
                           //   GL_COLOR_ATTACHMENT0~N  颜色附件（N最大取决于硬件，通常≥8）
                           //   GL_DEPTH_ATTACHMENT      深度附件
                           //   GL_STENCIL_ATTACHMENT    模板附件
                           //   GL_DEPTH_STENCIL_ATTACHMENT 深度+模板合并
    GL_TEXTURE_2D,         // 纹理类型
    texColorBuffer,        // 纹理 ID
    0                      // mipmap 级别
);
```

4\. 创建深度+模板附件（RBO）

```glsl
unsigned int rbo;
glGenRenderbuffers(1, &rbo);
glBindRenderbuffer(GL_RENDERBUFFER, rbo);
glRenderbufferStorage(
    GL_RENDERBUFFER,       // target
    GL_DEPTH24_STENCIL8,   // 内部格式，可选值：
                           //   GL_DEPTH24_STENCIL8   深度24位+模板8位（最常用）
                           //   GL_DEPTH_COMPONENT24  纯深度
                           //   GL_DEPTH_COMPONENT32F 高精度深度（用于阴影贴图）
                           //   GL_STENCIL_INDEX8     纯模板
    SCR_WIDTH,
    SCR_HEIGHT
);
glFramebufferRenderbuffer(
    GL_FRAMEBUFFER,
    GL_DEPTH_STENCIL_ATTACHMENT,  // 附件点
    GL_RENDERBUFFER,
    rbo
);
```

5\. 检查完整性

```glsl
if (glCheckFramebufferStatus(GL_FRAMEBUFFER) != GL_FRAMEBUFFER_COMPLETE) {
    // 常见原因：附件尺寸不一致、格式不支持、没有颜色附件
    std::cout << "Framebuffer not complete!" << std::endl;
}
glBindFramebuffer(GL_FRAMEBUFFER, 0);  // 解绑，恢复默认帧缓冲
```

**渲染循环中使用示例**

```glsl
// ── Pass 1：渲染到 FBO ──────────────────────────
glBindFramebuffer(GL_FRAMEBUFFER, fbo);
glEnable(GL_DEPTH_TEST);
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
// ... 绘制场景 ...

// ── Pass 2：渲染到默认帧缓冲（屏幕）──────────────
glBindFramebuffer(GL_FRAMEBUFFER, 0);  // 0 = 默认帧缓冲
glDisable(GL_DEPTH_TEST);  // 全屏四边形不需要深度测试
glClear(GL_COLOR_BUFFER_BIT);
// 用 fbo 的颜色纹理做后处理，画到全屏四边形
glBindTexture(GL_TEXTURE_2D, texColorBuffer);
glDrawArrays(GL_TRIANGLES, 0, 6);
```

## 几何着色器（Geometry Shader）

几何着色器位于 **顶点着色器** 和 **片段着色器** 之间，是渲染管线中一个可选的阶段。它的核心能力是： **以完整的图元（primitive）作为输入，可以生成新的顶点来构造出全新的图元。**

### 1\. 渲染管线中的位置

```
顶点数据 → 顶点着色器 → 【几何着色器】 → 光栅化 → 片段着色器 → 屏幕
```

### 2\. 输入与输出声明

```glsl
layout(points) in;                          // 输入图元类型
layout(triangle_strip, max_vertices = 5) out; // 输出图元类型 + 最大顶点数
```

输入输出图元类型对应如下：

**输入图元类型**

| 输入关键字 | GL 绘制模式 | 每次接收顶点数 | gl\_in\[\] 索引 | 说明 |
| --- | --- | --- | --- | --- |
| points | GL\_POINTS | 1 | \[0\] | 每个顶点独立，最简单的模式 |
| lines | GL\_LINES | 2 | \[0\] \[1\] | 两两配对，不共享顶点 |
| lines\_adjacency | GL\_LINES\_ADJACENCY | 4 | \[0\] \[1\] \[2\] \[3\] | \[1\]-\[2\] 是实际线段，\[0\]/\[3\] 是邻接点 |
| triangles | GL\_TRIANGLES | 3 | \[0\] \[1\] \[2\] | 每 3 个顶点组成独立三角形 |
| triangles\_adjacency | GL\_TRIANGLES\_ADJACENCY | 6 | \[0\]~\`\[5\]\` | \[0\] \[2\] \[4\] 是三角形顶点，\[1\] \[3\] \[5\] 是邻接点 |

**输入图元顶点布局图**

```
points (1个顶点)          lines (2个顶点)          triangles (3个顶点)
                          
    [0]                    [0]────[1]                  [0]
     ·                                                  /\
                                                       /  \
                                                      /    \
                                                    [1]────[2]

lines_adjacency (4个顶点)              triangles_adjacency (6个顶点)
                                       
[0] ····· [1]────[2] ····· [3]                    [1]
 邻接      起点    终点      邻接                  / 
          ←实际线段→                            /   
                                             [0]────[2]
                                              |    /   \
                                              |   /     [3]
                                              |  /     /
                                             [4]────
                                               \
                                                [5]
                                       
                                       实际三角形: [0] [2] [4]
                                       邻接顶点:   [1] [3] [5]
```

**输出图元类型**

| 输出关键字 | 构成方式 | 适用场景 |
| --- | --- | --- |
| points | 每次 EmitVertex() 产生 1 个独立点 | 粒子效果、顶点标记 |
| line\_strip | 连续折线，每个新顶点与前一个相连 | 法线显示、线框、调试可视化 |
| triangle\_strip | 每 3 个连续顶点组成三角形，相邻三角形共享 2 个顶点 | 面片生成、Billboard、你的小房子 |

**输出图元构成图**

```
points:         line_strip:           triangle_strip:
                                      
 ·  ·  ·        1───2                  1───3───5
                     \                 |\ /|\ /|
 ·  ·  ·              3───4            | X | X |
                                       |/ \|/ \|
                                       2───4───6
EmitVertex()    EmitVertex() 连成线    EmitVertex() 连成三角形带
EndPrimitive()  EndPrimitive() 断开    EndPrimitive() 断开
各点独立        开始新折线             开始新三角形带
```

### 3\. 内置变量

几何着色器通过内置数组`gl_in[]`接收上游顶点着色器的输出：

在内部看起来（可能）是这样的：

```glsl
in gl_Vertex
{
    vec4  gl_Position;
    float gl_PointSize;
    float gl_ClipDistance[];
} gl_in[];
```

### 4\. 两个关键函数

- **`EmitVertex()`** ：将当前 `gl_Position`（以及所有 `out` 变量）"发射"为一个新顶点。调用后 `gl_Position` 和输出变量变为未定义，需要重新赋值。
- **`EndPrimitive()`** ：结束当前图元的构建。对于 `triangle_strip`，这意味着之前 `EmitVertex()` 产生的顶点序列组成一个三角形带。

### 5\. 传递数据

因为几何着色器接收的是整个图元，所以输入是 **数组形式** 。`points`图元只有 1 个顶点，所以用`gs_in[0]`；如果是`triangles`则有`gs_in[0]`、`gs_in[1]`、`gs_in[2]`。

### 总结

几何着色器的核心价值在于它能以图元为单位处理数据并动态生成新几何体，比顶点着色器（逐顶点）有更高层次的控制能力。但它也有性能开销，现代 OpenGL 中复杂的几何生成更推荐使用 Compute Shader 或 Tessellation Shader。

## 实例化

### 核心思想

实例化可以用来优化渲染同一个模型的大量副本（草地、粒子）。

传统做法：

```glsl
CPU → GPU: "画一棵树"  ← DrawCall 1
CPU → GPU: "画一棵树"  ← DrawCall 2
CPU → GPU: "画一棵树"  ← DrawCall 3
...重复10000次
```

每次 DrawCall 之间 CPU 都要等 GPU，GPU 也要等 CPU，这叫 **CPU-GPU 同步开销** ，与实际渲染的工作量无关，是纯粹的浪费。

实例化的思想：

```
CPU → GPU: "用这份数据，画10000棵树"  ← 仅1次 DrawCall
               GPU 自己循环处理
```

### 实例化的两个核心函数

```glsl
// 不使用索引缓冲的版本
glDrawArraysInstanced(
    GL_TRIANGLES,    // 图元类型
    0,               // 起始顶点
    vertexCount,     // 每个实例的顶点数
    instanceCount    // 实例数量
);

// 使用索引缓冲的版本（更常用）
glDrawElementsInstanced(
    GL_TRIANGLES,
    indexCount,      // 索引数量
    GL_UNSIGNED_INT,
    0,
    instanceCount    // 实例数量
);
```

这两个函数比普通版本多一个参数，就是 **实例数量** 。调用后 GPU 内部相当于执行了 instanceCount 遍绘制。

### 实例化数据的三种传递方式

**方式1：Uniform 数组**

```glsl
// 顶点着色器
uniform vec2 offsets[100];

void main() {
    vec2 offset = offsets[gl_InstanceID]; // 用内置变量索引
    gl_Position = vec4(aPos + offset, 0.0, 1.0);
}
// CPU端
for (int i = 0; i < 100; i++) {
    shader.setVec2("offsets[" + to_string(i) + "]", translations[i]);
}
glDrawArraysInstanced(GL_TRIANGLES, 0, 6, 100);
```

**优点** ：简单直观  
**缺点** ：受 Uniform 存储区大小限制，通常只适合几百个实例以内

**方式2：实例化顶点属性（Instance Attribute）**

```glsl
// 创建存储实例数据的VBO
unsigned int instanceVBO;
glGenBuffers(1, &instanceVBO);
glBindBuffer(GL_ARRAY_BUFFER, instanceVBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(offsets), offsets, GL_STATIC_DRAW);

// 配置为实例属性
glVertexAttribPointer(2, 2, GL_FLOAT, GL_FALSE, sizeof(glm::vec2), (void*)0);
glEnableVertexAttribArray(2);

glVertexAttribDivisor(2, 1); // ← 关键！设置分频率为1
```

这是最主流的方式，核心是 glVertexAttribDivisor。

glVertexAttribDivisor(index, divisor) 的含义：

| divisor | 效果 |
| --- | --- |
| 0（默认） | 每个顶点推进一次，普通顶点属性 |
| 1 | 每个实例推进一次，实例属性 |
| N | 每 N 个实例推进一次 |

**优点** ：无数量限制，GPU顺序读取，缓存友好，性能最佳

**方式3：SSBO（Shader Storage Buffer Object）**

```glsl
// 顶点着色器
layout(std430, binding = 0) readonly buffer InstanceData {
    mat4 modelMatrices[];
};

void main() {
    mat4 model = modelMatrices[gl_InstanceID];
    gl_Position = projection * view * model * vec4(aPos, 1.0);
}

GLuint ssbo;
glGenBuffers(1, &ssbo);
glBindBuffer(GL_SHADER_STORAGE_BUFFER, ssbo);
glBufferData(GL_SHADER_STORAGE_BUFFER, size, data, GL_STATIC_DRAW);
glBindBufferBase(GL_SHADER_STORAGE_BUFFER, 0, ssbo);
```

**优点** ：最灵活，可读写，计算着色器也能操作  
**缺点** ：需要 OpenGL 4.3+

**gl\_InstanceID**

顶点着色器中的内置变量，从 0 开始递增，标识当前正在处理的实例编号。

```glsl
void main() {
    // 三种用法

    // 1. 索引 uniform 数组
    vec2 pos = offsets[gl_InstanceID];

    // 2. 索引 SSBO
    mat4 model = modelMatrices[gl_InstanceID];

    // 3. 直接用于计算（实例化粒子）
    float t = float(gl_InstanceID) / float(totalCount);
    vec3 pos = mix(startPos, endPos, t);
}
```

使用实例化顶点属性时，gl\_InstanceID 和实例属性是等价的——实例属性本质上就是 GPU 内部用 gl\_InstanceID 去索引属性数组。

**传递 mat4 的特殊处理**

单个顶点属性最大只能传 vec4（4个float），而 mat4 需要 4 个 vec4，所以必须占用连续的4个 location：

```glsl
// mat4 拆成4个 vec4 传递
GLsizei vec4Size = sizeof(glm::vec4); // 16字节

glVertexAttribPointer(3, 4, GL_FLOAT, GL_FALSE, 4*vec4Size, (void*)0);            // 列0
glVertexAttribPointer(4, 4, GL_FLOAT, GL_FALSE, 4*vec4Size, (void*)(1*vec4Size)); // 列1
glVertexAttribPointer(5, 4, GL_FLOAT, GL_FALSE, 4*vec4Size, (void*)(2*vec4Size)); // 列2
glVertexAttribPointer(6, 4, GL_FLOAT, GL_FALSE, 4*vec4Size, (void*)(3*vec4Size)); // 列3

glVertexAttribDivisor(3, 1);
glVertexAttribDivisor(4, 1);
glVertexAttribDivisor(5, 1);
glVertexAttribDivisor(6, 1);

// GLSL 中直接声明 mat4，驱动自动合并4个location
layout(location = 3) in mat4 instanceMatrix;
// 等价于 location 3,4,5,6 各存一列
```

**与 VAO 的关系**

VAO 记录了每个属性 location 对应哪个 VBO 以及分频率。一个 VAO 可以同时关联：

```glsl
VAO
├─ location 0,1,2 → meshVBO（divisor=0，每顶点更新）网格顶点数据
└─ location 3,4,5,6 → instanceVBO（divisor=1，每实例更新）实例变换矩阵
```

渲染时只需 glBindVertexArray(VAO) 然后调用 Instanced 绘制，GPU 自动按照 VAO 的记录取数据。

**性能模型**

实例化消除了 CPU 的提交瓶颈，让 GPU 满负荷工作。实例数量越多，收益越明显。实例数量极少时（\<10），反而增加了少量额外开销。

```
非实例化：
for 100000次:
    CPU 设置 uniform model
    CPU 提交 DrawCall 命令
    GPU 等待 CPU...
    GPU 画一个rock
= 100000次 CPU→GPU 往返

实例化：
CPU 上传一次数据到instanceVBO
CPU 提交一次 glDrawElementsInstanced
GPU 自动画100000个rock
= 1次 CPU→GPU 往返
```

## 抗锯齿

### 1\. 锯齿产生的原因

光栅化时，GPU 判断每个像素中心是否在三角形内。像素要么被着色要么不被着色，导致边缘呈现阶梯状——即 **锯齿（aliasing）** 。

### 2\. 主要抗锯齿技术

**（1）MSAA（多重采样抗锯齿）— OpenGL 原生支持**

**原理** ：每个像素内部取多个采样点（通常 2/4/8/16 个），分别判断是否在三角形内，然后按覆盖比例混合颜色。

**使用步骤** ：

```glsl
// 第一步：创建窗口前设置采样数（GLFW 示例）
glfwWindowHint(GLFW_SAMPLES, 4);  // 4x MSAA

// 第二步：启用多重采样
glEnable(GL_MULTISAMPLE);
```

这是最简单的方式，GLFW 和 OpenGL 驱动会自动处理多重采样相关的帧缓冲创建。

**（2）离屏 MSAA（自行管理帧缓冲）**

当使用自定义帧缓冲（FBO）时，需要手动创建多重采样纹理：

```glsl
// 创建多重采样纹理
GLuint msaaTexture;
glGenTextures(1, &msaaTexture);
glBindTexture(GL_TEXTURE_2D_MULTISAMPLE, msaaTexture);
glTexImage2DMultisample(GL_TEXTURE_2D_MULTISAMPLE, 4, GL_RGB, width, height, GL_TRUE);

// 创建多重采样渲染缓冲（深度/模板）
GLuint msaaRBO;
glGenRenderbuffers(1, &msaaRBO);
glBindRenderbuffer(GL_RENDERBUFFER, msaaRBO);
glRenderbufferStorageMultisample(GL_RENDERBUFFER, 4, GL_DEPTH24_STENCIL8, width, height);

// 创建 FBO 并附加
GLuint msaaFBO;
glGenFramebuffers(1, &msaaFBO);
glBindFramebuffer(GL_FRAMEBUFFER, msaaFBO);
glFramebufferTexture2D(GL_FRAMEBUFFER, GL_COLOR_ATTACHMENT0, GL_TEXTURE_2D_MULTISAMPLE, msaaTexture, 0);
glFramebufferRenderbuffer(GL_FRAMEBUFFER, GL_DEPTH_STENCIL_ATTACHMENT, GL_RENDERBUFFER, msaaRBO);

// 渲染完成后，Blit 到普通帧缓冲进行 resolve
glBindFramebuffer(GL_READ_FRAMEBUFFER, msaaFBO);
glBindFramebuffer(GL_DRAW_FRAMEBUFFER, 0); // 默认帧缓冲或中间FBO
glBlitFramebuffer(0, 0, width, height, 0, 0, width, height, GL_COLOR_BUFFER_BIT, GL_NEAREST);
```

**关键点** ：多重采样纹理不能直接在 shader 中用`texture()`采样，必须先通过`glBlitFramebuffer`resolve 到普通纹理，或者在 shader 中用`texelFetch`配合`sampler2DMS`。

**（3）后处理抗锯齿**

这些技术在已渲染的图像上全屏后处理， **不依赖硬件多重采样** ：

| 技术 | 特点 |
| --- | --- |
| FXAA | 快速，质量一般，通过检测像素亮度差异来平滑边缘 |
| SMAA | 基于边缘检测的形态学抗锯齿，质量优于 FXAA |
| TAA | 时间性抗锯齿，利用前几帧信息，效果最好但可能有鬼影 |

FXAA 示例片段着色器核心思路：

```glsl
// 简化 FXAA 思路
uniform sampler2D screenTexture;
uniform vec2 inverseScreenSize; // 1.0 / vec2(screenWidth, screenHeight)

void main() {
    vec3 rgbM  = texture(screenTexture, TexCoords).rgb;
    vec3 rgbNW = texture(screenTexture, TexCoords + vec2(-1.0, -1.0) * inverseScreenSize).rgb;
    vec3 rgbNE = texture(screenTexture, TexCoords + vec2( 1.0, -1.0) * inverseScreenSize).rgb;
    vec3 rgbSW = texture(screenTexture, TexCoords + vec2(-1.0,  1.0) * inverseScreenSize).rgb;
    vec3 rgbSE = texture(screenTexture, TexCoords + vec2( 1.0,  1.0) * inverseScreenSize).rgb;
    
    // 计算亮度，检测边缘，沿边缘方向混合...
}
```

**3\. 各方案对比**

| 方案 | 性能开销 | 画质 | 实现难度 | 适用场景 |
| --- | --- | --- | --- | --- |
| MSAA 4x | 中等（显存×4） | 好 | 低 | 前向渲染 |
| MSAA 8x | 较高 | 很好 | 低 | 对质量要求高 |
| FXAA | 很低 | 一般 | 中 | 性能优先 |
| SMAA | 低 | 较好 | 中 | 延迟渲染 |
| TAA | 低 | 最好 | 高 | 现代引擎 |

**4\. 注意事项**

- **MSAA 对延迟渲染不友好** ：因为 G-Buffer 中的几何信息在 resolve 时会丢失边缘信息，所以延迟渲染管线一般用 FXAA/SMAA/TAA。
- **采样数越多性能越低** ：4x 是性价比最佳的选择。
- **MSAA 只平滑几何边缘** ，对纹理内部的锯齿（如透明纹理 alpha 边缘）无效，需要配合 `GL_SAMPLE_ALPHA_TO_COVERAGE` 处理。

发布于 2026-04-03 22:10・四川

赞同 6
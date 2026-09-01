# 常见问题（FAQ）

## 语言定位

### mio 是什么类型的语言？

曾经的 mio 提供解释器，但现在不再维护。

mio 是一种编译型系统编程语言：编译器将 `.mio` 源文件翻译为 LLVM IR，再由 LLD 链接生成原生可执行文件。

它不依赖解释器或虚拟机，运行时就是生成的原生代码。

### mio 与 C / C++ 有什么关系？

mio 的语法接近 C，并借鉴了 C++ 的面向对象与泛型特性。mio 可以直接调用 C 标准库（`printf`、`malloc` 等通过 `extern` 声明使用），因此 C 开发者可以很快上手。~~（真的很快哦）~~

### mio 是"又一个 C++ 变体"吗？

并不是！

mio 是独立的语言：类型写在变量名后（`x: i32`），指针使用前缀写法（`*T`），有隐式返回、模板 `$...$` 语法、`@if` 条件编译等自有特性。mio 的定位是轻量、可编译、面向系统编程。

mio 不是 C/C++ 的变体哦！

## 语法与编程

### 为什么没有 `struct` 关键字？


我也不造啊，老文档里有 `struct` 但似乎并没有实现。

可以使用 `class` 实现！

注：`class` 默认是引用语义（通过指针操作）和 C/C++ 的 `struct` 是不同的。

### 指针的 `*` 为什么写在类型前面？

`*T`、`&T`、`&&T` 都是前缀形式，多层指针写作 `**T`。这与"类型跟在变量名后"（`x: *T`）的声明风格一致，也避免了 `char*` / `char *` / `char * x` 之类的歧义。

~~Only Mio Can Do!~~

### `&&T` 是什么？

`&&T` 是右值引用，用于表达"临时对象"的引用语义。

注意在表达式位置 `&&` 仍是逻辑与运算符，类型位置才表示右值引用。

### `*char`？ `std::string`？

和 C++ 中的 C风格字符串 以及 `std::string` 类似：

- `*char` 是裸指针字符串
- `std::string`（位于 `std` 命名空间）自动管理内存，提供 `size()`、`contains()`、`substr()`、`operator+`，更方便！


### `if` 条件为什么必须加括号？

`if (条件)` 的括号是语法的一部分，~~你不如问一问 C/C++ 为什么也要加括号。~~

`while`、`for` 同理。

### 什么是隐式返回？

函数体最后一条语句如果是一个**不以分号结尾的表达式**，该表达式的值就是返回值：

```mio
i32 add(a: i32, b: i32) {
    a + b
}
```

与 `return a + b;` 等价。忘记加分号可能让函数意外"多返回一个值"，因此要注意区分：以分号结尾的表达式只是表达式语句。

### 类为什么是引用语义？

`class` 的对象通过指针操作：`var b = a;` 使 `b` 与 `a` 指向同一个对象。这与 C++ 的引用语义一致，避免了大对象复制开销，也让 vtable 指针 等的实现更自然。

## 编译与工具链

### 如何安装 mio 编译器？

从 [Releases](https://github.com/mioLanguage/mio/releases) 下载预编译二进制，加入系统 PATH 即可。

也可以自己编译哦，详见其他文档。


### 编译错误信息的格式是什么？

统一为 `文件名:行:列: error: 消息`：

```
test.mio:3:9: error: expected ';', got 'IDENT'
```

根据行号与列号定位即可。

### `--release` 与 `-O2` 有什么区别？

`-O2` 只设置优化级别

`--release` 隐含 `-O2` 并启用目标文件缓存（源文件未修改时跳过编译，输出 `[cache] using cached object file ...`）。

### `import "stdio"` 和 `import stdio` 有什么区别？

带引号的是**文件导入**：`import "stdio";` 在当前文件所在目录与 `-I` 路径中查找 `stdio.mio` 并编译其内容

`import stdio;`（裸名）是**命名空间导入**，相当于 `using namespace`，需要该文件已经被导入过。文件导入会自动追加 `.mio` 后缀并去重

很好的一点是重复导入不会报错！

```mio
import "std";   # 导入 std.mio 文件
import std;     # 之后可用 unqualified 名称引用 std 命名空间中的声明
```

### 为什么 `import` 找不到我的头文件？

文件导入 `import "stdio";` 按顺序搜索：当前文件所在目录 → `-I` 指定路径。编译器也会自动将 `mioc` 可执行文件附近的 `include/`（或 `../include/`）加入搜索路径。自定义路径用 `-I ./include` 指定。

## 标准库

### 标准库在哪个文件里？

`include/` 目录：`stdio.mio`、`string.mio`、`stdlib.mio`、`math.mio`、`clib.mio`、`std.mio`。`import "std";` 会导入全部基础声明（stdio、string、stdlib、clib）并引入命名空间 `std`。

> [!NOTE]
> `std` 包含一部分数学函数（`std::sin` 等）

### 算法函数为什么都用"指针 + 长度"而不是容器？

`std::sort(ptr, n)` 等算法以 `*T` + `u64` 为参数，适用于任何连续内存（栈数组、`malloc` 内存、`vector` 的缓冲区），不需要容器类型。对数组取首元素地址即可使用：`std::sort(&arr[0], 5)`。注意这些算法是模板函数，当前版本模板调用尚不可用，参见下文"已知限制"。

## 错误与疑难


### `override` 报错"不重写任何基类虚函数"？

`override` 必须对应基类中存在的 `virtual` 方法（方法名与签名一致）。检查：基类方法是否声明了 `virtual`、子类方法名或参数是否与基类完全一致。

## 已知 BOOM（2026-08）😭😭

以下是当前编译器已知的问题与限制，后续版本会逐步修复。😭😭😭😭😭😭😭😭😭😭

### 模板调用与模板类实例化不可用

模板**定义**可以正常编译，但模板**调用**与模板**实例化**似乎并不稳定。

- 模板函数（`math::max`、`std::sort`、`std::vector` 等）当前不能调用
- 模板类（`vector`、`optional`、`Map`、`SharedPtr` 等）不能实例化
- 非模板类不受影响：`std::string`、`std::Range` 可用。

### 子类不能直接访问基类成员

继承字段与基类方法在子类中不可见（编译报错 `field 'xxx' not found`）。可用的模式：

```mio
class Animal {
public:
    name: *char;

    Animal(n: *char) {
        this.name = n;
    }
};

class Cat(Animal:public) {
public:
    Cat(name: *char): Animal(name) {}   # 调用基类构造函数可以
    void meow() {}                      # 子类自己的方法可以
};
```

### 类内 `static` 方法会导致编译器崩溃

在类内部声明 `static` 方法会使编译器段错误崩溃（退出码 139）。顶层 `static` 函数不受影响。请勿在类内使用 `static`。

### 类型推导只支持字面量

`var` 类型推导仅适用于局部变量 + 字面量（整数、浮点、布尔、字符、字符串、数组）。以下情况**不能**推导，必须写显式类型：

```mio
var g: i32 = 42;            # 全局变量：不能推导，写显式类型

enum Color {
    Red,
    Green,
    Blue
}

i32 add(a: i32, b: i32) {
    return a + b;
}

i32 main() {
    var r: i32 = add(10, 20);   # 函数调用结果：不能推导，写显式类型
    var c: Color = Red;         # 枚举成员：不能推导，写显式类型
    return 0;
}
```

### 顶层只允许声明

顶层不能写表达式语句（`printf("hi");` 会报 `expected declaration`）。可执行代码必须放在函数里。

### `math` 与 `std` 不能同时导入

两者都声明了同名数学函数（`sin` 等），同时导入会报重复定义错误。一般只需 `import "std";`。

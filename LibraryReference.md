# 标准库参考

本文档是 mio 标准库的参考手册。标准库由 `include/` 目录下的 mio 头文件提供，全部用 mio 语言编写（多数函数是 C 标准库的 `extern` 声明）。

使用标准库前需要先 `import`（文件导入带引号）：

```mio
import "stdio";    # C 标准 I/O
import "string";   # 字符串与内存操作
import "stdlib";   # 内存分配、进程控制、随机数
import "math";     # 数学函数
import "clib";     # 标准流与常量
```

> [!NOTE]
> 上面的导入示例逐个引入各基础模块。`std` 已包含 `stdio`、`string`、`stdlib`、`clib` 的声明和数学函数（`std::sin` 等），一般只需 `import "std";`。**不要同时导入 `math` 与 `std`**，两者的数学函数会重复声明。

模块列表：

| 模块 | 头文件 | 主要内容 |
|------|--------|----------|
| `stdio` | `stdio.mio` | 格式化输入输出、文件操作 |
| `string` | `string.mio` | 字符串与内存操作 |
| `stdlib` | `stdlib.mio` | 内存分配、进程控制、随机数 |
| `math` | `math.mio` | 数学函数与数值工具 |
| `clib` | `clib.mio` | 标准流、常用常量 |
| `std` | `std.mio` | 算法、容器、工具（命名空间 `std`）|
| `stl` | `stl.mio` | 容器与算法扩展库（命名空间 `stl`）|
| `windows` | `windows.mio` | `windows.h` 的 mio 翻译（实验性，见 [第 8 节](#8-windows实验性)）|

## 1. stdio — 标准输入输出

声明了 C 标准库 `<stdio.h>` 的 I/O 函数。

### 1.1 格式化输出

| 函数 | 说明 |
|------|------|
| `i32 printf(fmt: *char, ...)` | 格式化输出到标准输出 |
| `i32 sprintf(buf: *char, fmt: *char, ...)` | 格式化写入缓冲区 |
| `i32 snprintf(buf: *char, size: u64, fmt: *char, ...)` | 限制长度的格式化写入 |
| `i32 fprintf(stream: *char, fmt: *char, ...)` | 格式化写入指定流 |
| `i32 puts(s: *char)` | 输出字符串并换行 |
| `i32 putchar(c: i32)` | 输出单个字符 |

### 1.2 格式化输入

| 函数 | 说明 |
|------|------|
| `i32 scanf(fmt: *char, ...)` | 从标准输入读取格式化数据 |
| `i32 sscanf(buf: *char, fmt: *char, ...)` | 从缓冲区读取格式化数据 |
| `i32 fscanf(stream: *char, fmt: *char, ...)` | 从指定流读取格式化数据 |
| `i32 getchar()` | 读取单个字符 |
| `*char gets(buf: *char)` | 读取一行 |
| `*char fgets(buf: *char, size: i32, stream: *char)` | 从流读取一行 |

### 1.3 文件操作

| 函数 | 说明 |
|------|------|
| `*char fopen(filename: *char, mode: *char)` | 打开文件，返回文件流 |
| `*char freopen(filename: *char, mode: *char, stream: *char)` | 重新打开文件 |
| `i32 fclose(stream: *char)` | 关闭文件流 |
| `i32 fflush(stream: *char)` | 刷新缓冲区 |
| `i32 remove(filename: *char)` | 删除文件 |
| `i32 rename(oldname: *char, newname: *char)` | 重命名文件 |
| `*char tmpfile()` / `*char tmpnam(buf: *char)` | 临时文件 |
| `i32 fseek(stream: *char, offset: i64, origin: i32)` | 移动文件位置 |
| `i64 ftell(stream: *char)` | 获取文件位置 |
| `void rewind(stream: *char)` | 回到文件开头 |
| `i32 feof(stream: *char)` / `i32 ferror(stream: *char)` | 检测文件尾 / 错误 |
| `void clearerr(stream: *char)` | 清除错误标志 |
| `i32 fgetc(stream: *char)` / `i32 fputc(c: i32, stream: *char)` | 单字符读写 |
| `i32 ungetc(c: i32, stream: *char)` | 退回字符 |
| `u64 fread(ptr: *char, size: u64, count: u64, stream: *char)` | 读数据块 |
| `u64 fwrite(ptr: *char, size: u64, count: u64, stream: *char)` | 写数据块 |
| `void setbuf(stream: *char, buf: *char)` / `i32 setvbuf(...)` | 设置缓冲区 |
| `void perror(s: *char)` | 输出错误信息 |

文件流类型统一为 `*char`（`FILE*` 的指针表示）。配合 `clib` 的 `stdin`、`stdout`、`stderr` 使用。

## 2. string — 字符串与内存操作

声明了 C 标准库 `<string.h>` 的函数。

### 2.1 字符串函数

| 函数 | 说明 |
|------|------|
| `u64 strlen(s: *char)` | 字符串长度 |
| `*char strcpy(dst: *char, src: *char)` | 复制字符串 |
| `*char strncpy(dst: *char, src: *char, n: u64)` | 复制前 n 个字符 |
| `i32 strcmp(a: *char, b: *char)` | 比较字符串 |
| `i32 strncmp(a: *char, b: *char, n: u64)` | 比较前 n 个字符 |
| `*char strcat(dst: *char, src: *char)` | 拼接字符串 |
| `*char strncat(dst: *char, src: *char, n: u64)` | 拼接前 n 个字符 |
| `*char strchr(s: *char, c: i32)` | 查找字符首次出现位置 |
| `*char strrchr(s: *char, c: i32)` | 查找字符最后出现位置 |
| `*char strstr(haystack: *char, needle: *char)` | 查找子串 |
| `*char strdup(s: *char)` | 复制字符串到新内存 |

### 2.2 内存函数

| 函数 | 说明 |
|------|------|
| `*char memcpy(dst: *char, src: *char, n: u64)` | 复制内存块 |
| `*char memmove(dst: *char, src: *char, n: u64)` | 移动内存块（可重叠）|
| `*char memset(dst: *char, c: i32, n: u64)` | 填充内存块 |
| `i32 memcmp(a: *char, b: *char, n: u64)` | 比较内存块 |

## 3. stdlib — 通用工具

声明了 C 标准库 `<stdlib.h>` 的函数。

### 3.1 内存分配

| 函数 | 说明 |
|------|------|
| `*char malloc(size: u64)` | 分配内存 |
| `*char calloc(count: u64, size: u64)` | 分配并清零 |
| `*char realloc(ptr: *char, size: u64)` | 调整内存大小 |
| `void free(ptr: *char)` | 释放内存 |

### 3.2 进程与环境

| 函数 | 说明 |
|------|------|
| `void exit(status: i32)` | 终止进程 |
| `i32 atexit(func: *char)` | 注册退出回调 |
| `i32 system(command: *char)` | 执行系统命令 |
| `*char getenv(name: *char)` | 读取环境变量 |

### 3.3 数值与随机数

| 函数 | 说明 |
|------|------|
| `i32 abs(x: i32)` / `i64 labs(x: i64)` | 绝对值 |
| `i32 rand()` | 随机数 |
| `void srand(seed: u32)` | 设置随机数种子 |

## 4. math — 数学函数

声明了 C 标准库 `<math.h>` 的函数，并提供了 mio 实现的模板工具函数。

### 4.1 C 数学函数

| 函数 | 说明 |
|------|------|
| `f64 sin / cos / tan(x: f64)` | 三角函数 |
| `f64 asin / acos / atan(x: f64)` | 反三角函数 |
| `f64 atan2(y: f64, x: f64)` | 反正切（四象限）|
| `f64 sinh / cosh / tanh(x: f64)` | 双曲函数 |
| `f64 sqrt(x: f64)` | 平方根 |
| `f64 pow(x: f64, y: f64)` | 幂 |
| `f64 exp(x: f64)` | e 的 x 次方 |
| `f64 log(x: f64)` / `f64 log10(x: f64)` | 自然对数 / 常用对数 |
| `f64 floor(x: f64)` / `f64 ceil(x: f64)` | 向下 / 向上取整 |
| `f64 fabs(x: f64)` | 绝对值 |
| `f64 fmod(x: f64, y: f64)` | 浮点取模 |

### 4.2 模板工具函数

以下函数是模板，适用于任何支持相应运算符的类型：

| 函数 | 说明 |
|------|------|
| `T abs(x: T)` | 绝对值 |
| `T max(a: T, b: T)` | 最大值 |
| `T min(a: T, b: T)` | 最小值 |
| `T clamp(x: T, lo: T, hi: T)` | 限制在 [lo, hi] 区间 |

> [!NOTE]
> 这些是模板函数，调用时由实参自动推导 `T`（如 `max(3, 5)` 推导 `T = i32`）。

### 4.3 数值算法

| 函数 | 说明 |
|------|------|
| `f64 math_pow_i(base: f64, exp: i32)` | 整数次幂 |
| `f64 math_factorial(n: i32)` | 阶乘 |
| `i32 math_gcd(a: i32, b: i32)` | 最大公约数 |
| `i32 math_lcm(a: i32, b: i32)` | 最小公倍数 |
| `i32 math_is_prime(n: i32)` | 素数判定（返回 1 / 0）|
| `f64 math_deg_to_rad(deg: f64)` | 角度转弧度 |
| `f64 math_rad_to_deg(rad: f64)` | 弧度转角度 |

## 5. clib — 标准流与常量

声明 C 标准库的全局变量和常量。

### 5.1 标准流

| 变量 | 类型 | 说明 |
|------|------|------|
| `stdin` | `*char` | 标准输入 |
| `stdout` | `*char` | 标准输出 |
| `stderr` | `*char` | 标准错误 |

### 5.2 常量

| 常量 | 类型 | 值 |
|------|------|----|
| `SEEK_SET` | `i32` | 文件开头 |
| `SEEK_CUR` | `i32` | 当前位置 |
| `SEEK_END` | `i32` | 文件末尾 |
| `EOF` | `i32` | -1，文件结束标志 |
| `NULL` | `*void` | 空指针 |

## 6. std — 综合标准库

`std.mio` 依赖并导入 `stdlib`、`string`、`stdio`、`clib`，因此 `import "std";` 即可获得全部基础声明。所有内容位于命名空间 `std` 内。

> [!NOTE]
> 6.1–6.5 的通用工具与算法、6.7 起的容器类（`vector`、`optional`、`Map`、`SharedPtr` 等）大多是模板，调用 / 实例化时按实参推导模板参数（如 `std::sort(&arr[0], 5)` 推导 `T = i32`；类模板写作 `std::vector$i32$`）。

### 6.1 通用工具

| 函数 | 说明 |
|------|------|
| `void swap(a: *T, b: *T)` | 交换两个值 |
| `T min(a: T, b: T)` / `T max(a: T, b: T)` | 最小 / 最大值 |
| `T clamp(x: T, lo: T, hi: T)` | 限制在 [lo, hi] |
| `i32 compare(a: T, b: T)` | 比较，返回 -1 / 0 / 1 |
| `T move(val: T)` | 模拟移动语义 |
| `T forward(val: T)` | 完美转发（模拟）|

### 6.2 算法（以指针 + 长度操作数组）

| 函数 | 说明 |
|------|------|
| `i64 find(ptr: *T, n: u64, val: T)` | 查找首个匹配，返回下标。未找到返回 -1 |
| `i64 find_last(ptr: *T, n: u64, val: T)` | 查找最后一个匹配 |
| `i64 adjacent_find(ptr: *T, n: u64)` | 查找首对相邻相等元素 |
| `void fill(ptr: *T, n: u64, val: T)` | 填充 |
| `void copy(src: *T, dst: *T, n: u64)` | 复制 |
| `void reverse(ptr: *T, n: u64)` | 反转 |
| `void rotate(ptr: *T, n: u64, k: u64)` | 左旋转 k 位 |
| `void sort(ptr: *T, n: u64)` | 冒泡排序（升序）|
| `i32 binary_search(ptr: *T, n: u64, val: T)` | 二分查找，返回 1 / 0 |
| `i64 lower_bound(ptr: *T, n: u64, val: T)` | 第一个不小于 val 的位置 |
| `i64 upper_bound(ptr: *T, n: u64, val: T)` | 第一个大于 val 的位置 |
| `i32 all_of / any_of / none_of(ptr: *T, n: u64, pred: T)` | 是否全部 / 任一 / 均不相等 |
| `u64 count(ptr: *T, n: u64, val: T)` | 统计相等元素个数 |
| `void replace(ptr: *T, n: u64, old_val: T, new_val: T)` | 替换所有匹配值 |
| `i32 is_sorted(ptr: *T, n: u64)` | 是否升序 |
| `u64 unique(ptr: *T, n: u64)` | 去重（原地），返回新长度 |
| `void iota(ptr: *T, n: u64, start: T)` | 填充连续递增序列 |
| `T accumulate(ptr: *T, n: u64, init: T)` | 求和 |
| `i32 next_permutation(ptr: *T, n: u64)` | 下一个排列，存在返回 1 |
| `i32 prev_permutation(ptr: *T, n: u64)` | 上一个排列，存在返回 1 |

> [!NOTE]
> 算法的比较基于类型的 `<`、`>`、`==` 运算符，因此适用于重载了这些运算符的自定义类。

### 6.3 cmath 与数学

`std::sin` 等 20 个 C 数学函数与 `math` 模块相同！

而且我们另提供：

| 函数 | 说明 |
|------|------|
| `f64 pow_i(base: f64, exp: i32)` | 整数次幂 |
| `f64 factorial(n: i32)` | 阶乘 |
| `i32 gcd(a: i32, b: i32)` / `i32 lcm(a: i32, b: i32)` | 最大公约数 / 最小公倍数 |
| `i32 is_prime(n: i32)` | 素数判定 |
| `f64 deg_to_rad(deg: f64)` / `f64 rad_to_deg(rad: f64)` | 角度转换 |
| `T abs(x: T)` | 绝对值（模板）|

### 6.4 数值常量

| 常量 | 值 |
|------|----|
| `PI` | 3.14159265358979323846 |
| `E` | 2.71828182845904523536 |
| `I32_MAX` / `I32_MIN` | 2147483647 / -2147483648 |
| `I64_MAX` / `I64_MIN` | 9223372036854775807 / -9223372036854775808 |

### 6.5 内存工具

| 函数 | 说明 |
|------|------|
| `*T allocate(n: u64)` | 分配 n 个 T 的内存 |
| `void deallocate(ptr: *T)` | 释放内存 |
| `*T reallocate(ptr: *T, n: u64)` | 调整内存大小 |

### 6.6 string — 字符串类

自带内存管理的字符串类，成员函数：

| 成员 | 说明 |
|------|------|
| `string()` | 空字符串 |
| `string(s: *char)` / `string(other: string)` | 从 C 字符串 / 其他字符串构造（深拷贝）|
| `~string()` | 释放内部缓冲 |
| `string operator+(s: *char / other: string)` | 拼接，返回新字符串 |
| `void operator+=(s: *char / other: string)` | 追加 |
| `i32 operator== / != / < / > / <= / >=` | 比较 |
| `char operator[](idx: u64)` | 字符访问（越界返回 `\0`）|
| `&string operator=(other: string)` | 赋值（深拷贝），返回自身引用 |
| `*char c_str()` | 底层 C 字符串 |
| `u64 size()` | 长度 |
| `i32 empty()` | 是否为空 |
| `void append(s: *char)` / `void append_string(other: string)` | 追加 |
| `i32 compare(s: *char)` | 字典序比较 |
| `i32 equals(s: *char)` | 是否相等 |
| `i32 contains(sub: *char)` | 是否包含子串 |
| `char char_at(idx: u64)` | 字符访问 |
| `string substr(start: u64, len: u64)` | 取子串 |
| `i64 find(sub: *char)` | 查找子串，未找到返回 -1 |
| `void clear()` | 清空 |

```mio
import "std";

i32 main() {
    var s: std::string = "hello";
    s += " world";
    if (s.contains("world")) {
        printf("%s (%llu chars)\n", s.c_str(), u64(s.size()));
    }
    return 0;
}
```

### 6.7 vector — 动态数组

`vector$T$`，自动增长：

| 成员 | 说明 |
|------|------|
| `vector()` / `~vector()` | 构造 / 析构 |
| `T operator[](idx: u64)` | 下标访问 |
| `void push_back(val: T)` | 尾部插入（容量不足时倍增扩容）|
| `void pop_back()` | 删除尾部元素 |
| `T get(idx: u64)` | 读取元素 |
| `void set(idx: u64, val: T)` | 写入元素 |
| `*char data()` | 底层缓冲区指针 |
| `u64 size()` / `u64 capacity()` | 元素个数 / 容量 |
| `i32 empty()` | 是否为空 |
| `void clear()` | 清空（保留容量）|
| `void reserve(n: u64)` | 预留容量 |
| `void erase(idx: u64)` | 删除指定位置元素 |

### 6.8 optional — 可选值

| 成员 | 说明 |
|------|------|
| `optional()` | 空值 |
| `optional(val: T)` | 包含值 |
| `i32 has_value()` | 是否包含值 |
| `T value()` | 取值（空值时未定义）|
| `T value_or(default_val: T)` | 取值，空时返回默认值 |
| `void reset()` | 置空 |

### 6.9 result — 结果类型

`result$T, E$`，表示成功或失败：

| 成员 | 说明 |
|------|------|
| `result_ok(val: T)` | 构造成功结果 |
| `result_err(err: E)` | 构造失败结果 |
| `i32 is_ok()` / `i32 is_err()` | 状态判断 |
| `T unwrap()` | 取成功值（失败时未定义）|
| `E unwrap_err()` | 取错误值 |
| `T unwrap_or(default_val: T)` | 取成功值，失败时返回默认值 |

### 6.10 Tuple3 — 三元组

`Tuple3$T, U, V$`：构造 `Tuple3(a, b, c)`，成员 `get_first()`、`get_second()`、`get_third()`。

### 6.11 链表、栈与队列

| 容器 | 模板 | 成员 |
|------|------|------|
| `LinkedList$T$` | 双向链表 | `push_front` `push_back` `pop_front` `pop_back` `front` `back` `size` `empty` `clear` |
| `Stack$T$` | 栈 | `push` `pop` `top` `size` `empty` |
| `queue$T$` | 队列 | `push` `pop` `front` `back` `size` `empty` |

### 6.12 Map 与 Set

| 容器 | 模板 | 成员 |
|------|------|------|
| `Map$K, V$` | 键值表（线性查找）| `insert(key, val)` `get(key)` `contains(key)` `remove(key)` `size` `empty` `clear` |
| `Set$T$` | 集合 | `insert(val)` `contains(val)` `remove(val)` `size` `empty` `clear` |

### 6.13 SharedPtr — 引用计数指针

| 成员 | 说明 |
|------|------|
| `SharedPtr()` | 空指针 |
| `SharedPtr(val: T)` | 拷贝值并计数 |
| `SharedPtr(other: SharedPtr)` | 共享所有权，引用计数 +1 |
| `~SharedPtr()` | 引用计数 -1，归零时释放 |
| `T get()` | 取值 |
| `u64 use_count()` | 当前引用计数 |
| `i32 unique()` | 是否独占 |

### 6.14 Range — 整数区间迭代

| 成员 | 说明 |
|------|------|
| `Range(end: i64)` | 0 到 end（不含）|
| `Range(start: i64, end: i64)` | start 到 end（不含）|
| `Range(start: i64, end: i64, step: i64)` | 带步长（可为负）|
| `i32 has_next()` | 是否还有下一个值 |
| `i64 next()` | 取下一个值并前进 |
| `void reset()` | 回到起点 |

### 6.15 Bitset — 位集

| 成员 | 说明 |
|------|------|
| `Bitset(n: u64)` / `~Bitset()` | 构造（全 0）/ 析构 |
| `void set(idx: u64)` | 置 1 |
| `void reset(idx: u64)` | 置 0 |
| `void flip(idx: u64)` | 取反 |
| `i32 test(idx: u64)` | 测试位 |
| `u64 size()` | 位数 |
| `i32 all()` / `any()` / `none()` | 全部为 1 / 任一为 1 / 全 0 |
| `void clear()` | 全部置 0 |

### 6.16 时间工具

| 函数 | 说明 |
|------|------|
| `i64 clock()` | 处理器时间 |
| `i64 time()` | 当前时间戳 |
| `void sleep_ms(ms: u64)` | 休眠指定毫秒数 |

### 6.17 类型特征

| 函数 | 说明 |
|------|------|
| `i32 is_signed$T$()` | T 是否为有符号类型 |
| `i32 is_unsigned$T$()` | T 是否为无符号类型 |

### 6.18 make_pair

`void make_pair(first: *T, second: *U, out_first: *T, out_second: *U)` — 将两个值写入输出参数，用于模拟 pair 构造。

## 7. stl — 容器与算法扩展库

`import "stl";` 引入命名空间 `stl`（`stl.mio` 内部会先 `import "std"`）。这个库是 3.7.36 新增的扩展库：容器大多以类模板定义，使用时写 `stl::容器名$类型$`（如 `stl::Deque$i32$`）。

> [!WARNING]
> `stl` 仍在完善中。`HashSet`、`HashMap` 等疑似有问题。

### 7.1 pair

`pair$T,U$`：构造 `pair(f, s)`，字段 `first`、`second`，支持 `==`、`!=`、`<` 比较。

### 7.2 函数对象（仿函数）

| 类 | 说明 |
|----|------|
| `less$T$` / `greater$T$` | 小于 / 大于比较 |
| `equal_to$T$` / `not_equal_to$T$` | 相等 / 不等比较 |
| `plus$T$` / `minus$T$` / `multiplies$T$` / `divides$T$` / `modulus$T$` | 四则与取模 |
| `negate$T$` | 取负 |

这些类都重载了 `operator()`，可以像函数一样调用：`var lt: stl::less$i32$ = stl::less$i32$(); lt(1, 2);`

### 7.3 容器

| 容器 | 说明 |
|------|------|
| `Deque$T$` | 双端队列：`push_front` `push_back` `pop_front` `pop_back` `front` `back` `get` `set` `operator[]` `size` `empty` `clear` `reserve` |
| `PriorityQueue$T, is_max:i32=1$` | 优先队列，默认大顶堆（`is_max` 传 0 得到小顶堆）：`push` `top` `pop` `reserve` `size` `empty` |
| `Counter$T$` | 计数器：`inc` `add` `dec` `get` `clear` `size` `empty` |
| `UniquePtr$T$` | 独占所有权指针：`get` `raw_ptr` `is_null` |
| `BitSet`（非模板）| 位集，构造时给位数：`set` `reset` `flip` `test` `size` `all` `any` `none` `count` `clear` |
| `DSU`（非模板）| 并查集，构造时给元素个数：`find` `unite` `connected` `set_size` `set_count` |

### 7.4 StringView 与字符串工具

`StringView` 是非拥有的字符串视图（非模板类）：4 种构造（空、`*char`、`*char` + 长度、`std::string`），成员 `operator[]` `size` `empty` `c_str` `data_ptr` `compare` `starts_with` `ends_with` `substr` `find`，以及 `==` `!=` `<` `>` 比较。

| 函数 | 说明 |
|------|------|
| `u64 hash(data: *char, len: u64)` | FNV-1a 哈希 |
| `i32 str_starts_with(s: *char, prefix: *char)` / `i32 str_ends_with(s: *char, suffix: *char)` | 前缀 / 后缀判断 |
| `i64 str_index_of(s: *char, ch: char)` / `i64 str_last_index_of(s: *char, ch: char)` | 查找字符，未找到返回 -1 |
| `i32 char_is_digit / alpha / alnum / space / upper / lower(ch: char)` | 字符分类 |
| `char char_to_upper(ch: char)` / `char char_to_lower(ch: char)` | 大小写转换 |

### 7.5 算法（以指针 + 长度操作数组）

| 函数 | 说明 |
|------|------|
| `void merge_sort(ptr: *T, n: u64)` / `void merge(left: *T, left_n: u64, right: *T, right_n: u64, out: *T)` | 归并排序 |
| `void partial_sort(ptr: *T, n: u64, k: u64)` / `void stable_sort(ptr: *T, n: u64)` | 部分排序 / 稳定排序 |
| `u64 set_union / set_intersection / set_difference / set_symmetric_difference(a: *T, na: u64, b: *T, nb: u64, out: *T)` | 集合运算，返回结果长度 |
| `void partial_sum(src: *T, dst: *T, n: u64)` / `void adjacent_difference(src: *T, dst: *T, n: u64)` | 前缀和 / 相邻差 |
| `T inner_product(a: *T, b: *T, n: u64, init: T)` | 内积 |
| `i64 min_element(ptr: *T, n: u64)` / `i64 max_element(ptr: *T, n: u64)` | 最值下标 |
| `i32 equal(a: *T, na: u64, b: *T, nb: u64)` / `i32 lexicographical_compare(a: *T, na: u64, b: *T, nb: u64)` | 序列比较 |
| `u64 copy_if(src: *T, dst: *T, n: u64, pred: T)` / `u64 remove_if(ptr: *T, n: u64, val: T)` | 条件复制 / 删除，返回新长度 |
| `void shift_left(ptr: *T, n: u64, k: u64)` / `void shift_right(ptr: *T, n: u64, k: u64)` / `void generate(ptr: *T, n: u64, val: T)` | 平移 / 填充 |
| `void make_heap` `void push_heap` `void pop_heap` `void sort_heap` `i32 is_heap` 及 `sift_up_heap` / `sift_down_heap` | 堆操作 |

### 7.6 Random — 随机数

| 成员 | 说明 |
|------|------|
| `Random()` / `Random(seed_val: u64)` | 构造（默认种子）/ 指定种子 |
| `void seed(s: u64)` | 重新设置种子 |
| `u64 next_u64()` / `u32 next_u32()` / `i32 next_i32()` / `i64 next_i64()` / `f64 next_f64()` | 生成随机数 |
| `f64 next_f64_range(lo: f64, hi: f64)` / `i32 next_i32_range(lo: i32, hi: i32)` | 指定区间的随机数 |

```mio
import "stl";

i32 main() {
    var r: stl::Random = stl::Random(42);
    printf("%d\n", r.next_i32_range(1, 100));
    return 0;
}
```

## 8. windows（实验性）

`windows.mio`（约 29 万行）是 `windows.h` 的 mio 翻译版，包含大量 Windows API 的枚举、结构体与 `extern` 函数声明，用于在 mio 中直接调用 Win32 API。

> [!WARNING]
> 该模块**仍在测试中，当前不保证能正常编译使用**，请不要在项目里 `import "windows";`。相关进展见 [常见问题](FAQ) 与 GitHub 仓库。

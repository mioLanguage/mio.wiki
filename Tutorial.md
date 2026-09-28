# 教程

本教程从零开始介绍 mio 语言。你可以按顺序阅读，也可以在需要时直接跳到感兴趣的章节。所有示例都使用当前版本（mio 3.7）的语法，可以直接复制并编译运行。

阅读本教程不需要系统编程经验，但了解 C 或 C++ 会让学习过程更轻松。

## 目录

1. [开始使用](#1-开始使用)
2. [程序的基本结构](#2-程序的基本结构)
3. [变量与基本类型](#3-变量与基本类型)
4. [控制流](#4-控制流)
5. [函数](#5-函数)
6. [类型转换与 sizeof](#6-类型转换与-sizeof)
7. [枚举与联合体](#7-枚举与联合体)
8. [类与对象](#8-类与对象)
9. [继承与多态](#9-继承与多态)
10. [运算符重载](#10-运算符重载)
11. [模板](#11-模板)
12. [命名空间](#12-命名空间)
13. [宏与条件编译](#13-宏与条件编译)
14. [标准库入门](#14-标准库入门)
15. [下一步](#15-下一步)

## 1. 开始使用

首先按照[使用文档](Usage)安装 mio 编译器。安装完成后，用文本编辑器创建一个名为 `hello.mio` 的文件，内容如下：

```mio
import "stdio";

i32 main() {
    printf("Hello, mio!\n");
    return 0;
}
```

在终端中编译并运行：

```bash
mioc hello.mio
./hello.exe
```

程序输出：

```
Hello, mio!
```

逐行解释：

- `import "stdio";` 导入标准输入输出库文件（`stdio.mio`），`printf` 等函数定义在其中
- `i32 main() { ... }` 是程序入口，`i32` 是返回值类型（整数）
- `printf("Hello, mio!\n");` 输出一行文本，`\n` 是换行符
- `return 0;` 将 0 作为退出码返回给操作系统

> [!NOTE]
> mio 是编译型语言：`mioc` 将 `.mio` 源文件编译为原生可执行文件，运行时不依赖解释器或虚拟机。

## 2. 程序的基本结构

### 2.1 注释

`#` 之后的内容是注释，编译器会忽略它们，直到行尾：

```mio
# 这是一行注释
var x: i32 = 10;   # 行末注释
```

### 2.2 import 语句

`import` 用于引入其他文件中的声明，必须写在文件顶层。**导入文件时用引号包裹名称**：

```mio
import "stdio";           # 导入 stdio.mio（自动补 .mio 扩展名）
import "mylib.mio";       # 导入相对路径或 -I 路径下的 mio 文件
import "stdio", "string"; # 一次导入多个
```

不加引号的 `import 名称;` 是**命名空间导入**（把已导入命名空间的成员引入当前作用域），不读取文件：

```mio
import "std";   # 导入 std.mio，其中定义了命名空间 std
import std;     # 之后可以直接写 string、vector，而不必写 std::string
```

`import` 不会重复引入：同一个文件无论被导入多少次，其内容只生效一次。

### 2.3 main 函数

程序的入口是名为 `main` 的函数。它可以省略参数，也可以接收命令行参数：

```mio
import "stdio";

i32 main(argc: i32, argv: **char) {
    printf("argc = %d\n", argc);
    return 0;
}
```

## 3. 变量与基本类型

### 3.1 变量声明

用 `var` 声明变量，用 `const` 声明常量。格式为 `var 名称: 类型 = 初始值;`：

```mio
var x: i32 = 42;          # 32 位有符号整数
const PI: f64 = 3.14;     # 64 位浮点常量，不可修改
var name: *char = "mio";  # 指向字符串的指针
```

`const` 声明的常量一旦初始化就不能再赋值。

### 3.2 类型推导

**局部变量**提供初始值时，类型可以省略，编译器自动推导：

```mio
import "stdio";

i32 main() {
    var x = 42;          # i32
    var pi = 3.14;       # f64
    var flag = true;     # bool
    var ch = 'A';        # char
    var nums = {1, 2, 3};  # i32[3]，定长数组
    printf("%d %f %d %c %d\n", x, pi, flag, ch, nums[0]);
    return 0;
}
```

> [!NOTE]
> 类型推导目前只支持字面量。函数调用结果、类构造结果、枚举成员都**不能**推导，需要显式写出类型：`var result: i32 = add(10, 20);`。全局变量同样必须显式声明类型。

### 3.3 基本类型一览

| 类型 | 说明 | 示例 |
|------|------|------|
| `i8` ~ `i128` | 有符号整数 | `var a: i64 = 1;` |
| `u8` ~ `u128` | 无符号整数 | `var b: u32 = 42;` |
| `isize` / `usize` | 指针宽度整数 | `var n: usize = 100;` |
| `f32` / `f64` | 浮点数 | `var d: f64 = 3.14;` |
| `bool` | 布尔值 | `var ok: bool = true;` |
| `char` | 单个字符 | `var c: char = 'A';` |
| `T[N]` | 长度为 N 的数组 | `var arr: i32[3];` |
| `*T` | 指向 T 的指针（`*` 写在类型名前）| `var p: *i32;` |

### 3.4 数组

```mio
import "stdio";

i32 main() {
    var arr: i32[3] = {1, 2, 3};
    printf("%d\n", arr[0]);     # 1
    arr[1] = 20;                # 下标从 0 开始

    # 省略类型时，编译器根据元素推导数组类型
    var points = {10, 20, 30};  # i32[3]
    printf("%d\n", points[2]);  # 30
    return 0;
}
```

### 3.5 字符串

字符串字面量的类型是 `*char`（指向字符的指针）：

```mio
import "stdio";

i32 main() {
    var s: *char = "hello";
    printf("%s\n", s);
    return 0;
}
```

注意 `*char` 是 C 风格的裸指针字符串。需要长度信息、拼接、查找等能力时，可以使用标准库中的 `std::string` 类（见[标准库入门](#14-标准库入门)）。

## 4. 控制流

### 4.1 if 语句

`if` 的条件必须用括号括起来：

```mio
import "stdio";

i32 main() {
    var score: i32 = 85;
    if (score >= 90) {
        printf("A\n");
    } else if (score >= 80) {
        printf("B\n");
    } else {
        printf("C\n");
    }
    return 0;
}
```

`else if` 可以任意多个。条件为真时只执行第一个匹配分支。

单条语句可以省略大括号：

```mio
import "stdio";

i32 main() {
    var x: i32 = 1;
    if (x > 0) printf("正数\n");
    return 0;
}
```

### 4.2 while 循环

```mio
import "stdio";

i32 main() {
    var i: i32 = 0;
    while (i < 5) {
        printf("%d\n", i);
        i = i + 1;
    }
    return 0;
}
```

### 4.3 for 循环

`for` 循环由初始化、条件、更新三部分组成，各部分都可以省略：

```mio
import "stdio";

i32 main() {
    var i: i32 = 0;
    for (i = 0; i < 10; i = i + 1) {
        printf("%d\n", i);
    }

    # 省略初始化（i 在循环外声明）
    for (; i < 12; i = i + 1) {
        printf("%d\n", i);
    }

    # 循环变量可以就地声明
    for (var j: i32 = 0; j < 3; j = j + 1) {
        printf("%d\n", j);
    }
    return 0;
}
```

### 4.4 break 与 continue

- `break` 立即跳出当前循环
- `continue` 跳过本次迭代的剩余部分，进入下一次迭代

```mio
import "stdio";

i32 main() {
    var i: i32 = 0;
    for (i = 0; i < 100; i = i + 1) {
        if (i % 2 == 0) {
            continue;     # 跳过偶数
        }
        if (i > 20) {
            break;        # 超过 20 后终止
        }
        printf("%d\n", i);
    }
    return 0;
}
```

### 4.5 goto 与标签

`goto` 可以跳转到同一函数内的标签，标签以 `:` 开头：

```mio
import "stdio";

i32 main() {
    var i: i32 = 0;
    :loop
    printf("%d\n", i);
    i = i + 1;
    if (i < 5) {
        goto loop;
    }
    return 0;
}
```

> [!WARNING]
> `goto` 只能在同一函数内跳转。它不适合直接跳入或跳出 `if` 语句，否则可能绕过变量的初始化，产生难以察觉的问题。

## 5. 函数

### 5.1 定义与调用

函数由返回类型、函数名和参数列表定义，参数格式为 `名称: 类型`：

```mio
import "stdio";

i32 add(a: i32, b: i32) {
    return a + b;
}

i32 main() {
    var result: i32 = add(10, 20);   # result = 30
    printf("%d\n", result);
    return 0;
}
```

### 5.2 隐式返回

如果函数体最后一条语句是一个表达式且**不加分号**，该表达式的值就是函数的返回值：

```mio
i32 sum(a: i32, b: i32) {
    a + b
}
```

等价于 `return a + b;`。无返回值的函数返回类型用 `void`：

```mio
import "stdio";

void say_hello() {
    printf("hello\n");
}
```

### 5.3 默认参数值

参数可以指定默认值，调用时省略对应实参：

```mio
import "stdio";

i32 add(a: i32, b: i32 = 10) {
    return a + b;
}

i32 main() {
    var x: i32 = add(5);      # x = 15，b 使用默认值
    var y: i32 = add(5, 20);  # y = 25
    printf("%d %d\n", x, y);
    return 0;
}
```

### 5.4 变长参数

用 `...` 声明变长参数列表，配合 `printf` 这类格式化函数使用：

```mio
extern i32 printf(fmt: *char, ...);   # stdio.mio 中的声明
```

### 5.5 extern 声明

`extern` 用于声明在其他文件（通常是 C 库）中定义的函数，只声明不定义：

```mio
extern i32 printf(fmt: *char, ...);
```

标准库（`stdio`、`stdlib` 等）中的函数几乎都是用 `extern` 声明的 C 标准库函数。

### 5.6 static 函数

`static` 函数仅在当前文件内可见，不会导出到链接阶段：

```mio
import "stdio";

static void helper() {
    printf("helper\n");
}

i32 main() {
    helper();
    return 0;
}
```

### 5.7 函数指针

函数类型写成 `(参数类型,...)返回类型`，例如 `(i32,i32)i32`。函数名本身就是这种类型的值，可以存到变量里、当参数传、也可以从函数返回：

```mio
import "stdio";

i32 add(a: i32, b: i32) {
    return a + b;
}
i32 sub(a: i32, b: i32) {
    return a - b;
}

# 返回类型写在参数列表前，这就是"返回函数指针的函数"
(i32,i32)i32 pick(which: i32) {
    if (which == 0) {
        return add;
    }
    return sub;
}

# 函数指针作为参数
void apply(f: (i32,i32)i32, a: i32, b: i32) {
    printf("%d\n", f(a, b));
}

i32 main() {
    var f: (i32,i32)i32 = add;
    printf("%d\n", f(3, 4));     # 7（add），直接调用即可，不需要 *f
    f = sub;                     # 换一个函数
    printf("%d\n", f(10, 3));    # 7（sub）

    var g: (i32,i32)i32 = pick(0);
    apply(g, 1, 2);              # 3
    return 0;
}
```

要点：

- 变量、函数参数、函数返回类型、类字段都可以用函数类型
- 赋值时两侧类型必须完全一致（参数个数、类型、返回类型都相同）
- 可以用 `if (f == 0)` 判断函数指针是否为空
- 函数类型不能再用 `*`、`&` 修饰，也不能作为数组元素

### 5.8 类型别名 typename

`typename 别名 = 类型;` 给类型起别名（相当于 C++ 的 `typedef`），别名和原类型完全等价：

```mio
import "stdio";

typename Byte = u8;
typename BinOp = (i32,i32)i32;   # 函数类型也能起别名
typename IntArr = i32[8];

i32 add(a: i32, b: i32) {
    return a + b;
}

i32 main() {
    var b: Byte = 200;
    var arr: IntArr = {1, 2, 3, 4, 5, 6, 7, 8};
    var op: BinOp = add;
    printf("%d %d\n", i32(b), op(arr[0], arr[1]));   # 200 3
    return 0;
}
```

别名可以写在文件顶层、命名空间里、类里（用 `类名::别名` 引用），也可以写在函数里；写在函数里的别名同样对整个文件有效。同一文件里可以先使用后定义。

## 6. 类型转换与 sizeof

### 6.1 显式转换

使用类似函数调用的 C 风格转换语法：`目标类型(表达式)`：

```mio
import "stdio";

i32 main() {
    var x: f64 = 3.14;
    var y: i32 = i32(x);       # 浮点数转整数（向零截断），y = 3
    var z: i64 = i64(y);       # 整数扩展
    var n: u32 = u32(-1);      # 有符号转无符号
    printf("%d %d %u\n", y, z, n);
    return 0;
}
```

### 6.2 sizeof

`sizeof(类型)` 返回类型占用的字节数：

```mio
import "stdio";

i32 main() {
    printf("%llu\n", u64(sizeof(i32)));    # 4
    printf("%llu\n", u64(sizeof(i32[5])));  # 20
    return 0;
}
```

`sizeof` 的结果类型是 `usize`（指针宽度整数），必要时可显式转换为其他整数类型。

## 7. 枚举与联合体

### 7.1 枚举

```mio
import "stdio";

enum Color {
    Red,
    Green,
    Blue
}

enum Status {
    Ok = 0,
    Error = -1
}

i32 main() {
    var c: Color = Red;
    var s: Status = Ok;
    printf("%d %d\n", i32(c), i32(s));
    return 0;
}
```

不指定值时，枚举变体从 0 开始依次递增。变体以裸名称直接使用（`Red`、`Ok`）。枚举变量的类型需要显式写出（`var c = Red;` 不能推导类型）。

### 7.2 联合体

联合体的所有字段共享同一块内存，一次只能使用其中一个字段：

```mio
import "stdio";

union Value {
    int_val: i32;
    float_val: f64;
    bool_val: bool;
}

i32 main() {
    var v: Value;
    v.int_val = 42;
    printf("%d\n", v.int_val);

    v.float_val = 3.14;   # 写入浮点数会覆盖之前的整数
    return 0;
}
```

## 8. 类与对象

### 8.1 定义类

类用 `class` 定义，字段格式为 `名称: 类型;`，方法就是类内的函数。构造函数与类同名，析构函数以 `~` 开头：

```mio
import "stdio";

class Animal {
public:
    name: *char;

    Animal(name: *char) {
        this.name = name;
    }
    ~Animal() {
        printf("Animal destroyed\n");
    }
    void speak() {
        printf("Animal %s\n", this.name);
    }
};
```

`this` 在方法内指向当前对象。访问成员用 `.`：

```mio
import "stdio";

class Animal {
public:
    name: *char;

    Animal(name: *char) {
        this.name = name;
    }
    void speak() {
        printf("Animal %s\n", this.name);
    }
};

i32 main() {
    var a: Animal = Animal("Buddy");
    a.speak();      # Animal Buddy
    return 0;
}
```

~类默认是引用语义：`var b = a;` 使 `b` 与 `a` 引用同一个对象，而不是复制。~

好吧修复了，是默认浅拷贝。

### 8.2 访问控制

| 关键字 | 说明 |
|--------|------|
| `public:` | 公开成员，外部可访问（默认）|
| `private:` | 私有成员，仅类内部可访问 |
| `protected:` | 受保护成员，类及其子类可访问 |

```mio
class Counter {
private:
    count: i32;
public:
    Counter() {
        this.count = 0;
    }
    void increment() {
        this.count = this.count + 1;
    }
    i32 value() {
        return this.count;
    }
};
```

### 8.3 构造函数初始化列表

构造函数可以在参数列表后用冒号初始化字段：

```mio
class Point {
public:
    Point(x: f64, y: f64): x(x), y(y) {
    }
    x: f64;
    y: f64;
};
```

### 8.4 静态成员函数

`static` 声明不访问实例数据的方法。当前版本（2026-08）编译器对类内静态方法的代码生成尚有问题，建议优先使用文件级 `static` 函数（见 [5.6 节](#56-static-函数)）。

## 9. 继承与多态

### 9.1 继承

用 `类名(父类: 访问控制)` 声明继承。mio 支持单继承。子类构造函数用 `: 基类构造(参数)` 初始化基类：

```mio
import "stdio";

class Animal {
public:
    name: *char;

    Animal(name: *char) {
        this.name = name;
    }
};

class Dog(Animal:public) {
public:
    Dog(name: *char): Animal(name) {
    }
    void bark() {
        printf("Dog bark!\n");
    }
};

i32 main() {
    var dog: Dog = Dog("Buddy");
    dog.bark();
    return 0;
}
```

> [!NOTE]
> ~当前版本（2026-08）子类方法内部暂不能直接读写基类字段（`this.name` 会报 `field not found`），请通过基类构造函数完成初始化，子类只使用自己的成员与基类的 `virtual` 方法。~
已修复。

### 9.2 虚函数与重写

基类中用 `virtual` 声明虚函数，子类用 `override` 重写。通过基类引用调用时会分派到实际类型的方法（多态）：

```mio
import "stdio";

class Animal {
public:
    virtual void speak() {
        printf("Animal speak\n");
    }
};

class Dog(Animal:public) {
public:
    override void speak() {
        printf("Dog: woof!\n");
    }
};
```

### 9.3 纯虚函数

`= 0` 声明纯虚函数，该类成为抽象类，不能直接实例化：

```mio
class Shape {
public:
    virtual f64 area() = 0;
};
```

### 9.4 完整示例

```mio
import "stdio";

class Animal {
public:
    name: *char;

    Animal(name: *char) {
        this.name = name;
    }
    virtual void speak() {
        printf("Animal speak\n");
    }
};

class Cat(Animal:public) {
public:
    Cat(name: *char): Animal(name) {
    }
    override void speak() {
        printf("Cat meow!\n");
    }
};

i32 main() {
    var cat: Cat = Cat("Kitty");
    cat.speak();        # Cat meow!
    return 0;
}
```

## 10. 运算符重载

类可以定义 `operator` 开头的方法来重载运算符，如 `operator+`、`operator==`、`operator[]` 等：

```mio
import "stdio";

class Point {
public:
    x: f64;
    y: f64;

    Point(x: f64, y: f64): x(x), y(y) {
    }
    Point operator+(other: Point) {
        return Point(this.x + other.x, this.y + other.y);
    }
    i32 operator==(other: Point) {
        if (this.x == other.x && this.y == other.y) {
            return 1;
        }
        return 0;
    }
};

i32 main() {
    var p1: Point = Point(1.0, 2.0);
    var p2: Point = Point(3.0, 4.0);
    var p3: Point = p1 + p2;        # 调用 operator+
    printf("%f %f\n", p3.x, p3.y);  # 4.000000 6.000000
    printf("%d\n", p1 == p2);       # 0
    return 0;
}
```

类里还可以定义 `operator()`（这样的对象可以像函数一样调用，标准库 `stl` 的 `less`、`greater` 就是这样）。

### 10.1 字面量运算符

字面量运算符为字面量定义自定义后缀，写法是 `返回类型 operator""后缀(参数)`：

```mio
import "stdio";

u64 operator""km(x: u64) {      # 整数后缀，参数是 u64
    return x * 1000;
}

f64 operator""deg(x: f64) {     # 浮点后缀，参数是 f64
    return x * 3.141592653589793 / 180.0;
}

i32 main() {
    var d: u64 = 5km;             # 5000
    var a: f64 = 90.0deg;         # 1.570796...
    printf("%llu %f\n", d, a);
    return 0;
}
```

后缀必须紧跟字面量书写（`5km`、`90.0deg`）。运算符只能有一个参数，类型必须是 `u64`（整数）、`f64`（浮点）、`char`（字符）或 `*char`（字符串）之一；表达式的类型就是这个运算符的返回类型。

## 11. 模板

> [!WARNING]
> ~当前版本（2026-08）模板实例化存在已知问题：模板**定义**可以正常编译，但模板调用和模板类实例化暂不可用。本节示例展示定义语法，调用形式以文字说明。~
已修复。

### 11.1 函数模板

模板让同一份代码适用于多种类型。模板参数放在 `$` 之间，`T:typename` 表示类型参数（简写 `T` 等价）：

```mio
template$T:typename$
T max(a: T, b: T) {
    if (a > b) {
        return a;
    }
    return b;
}
```

调用时编译器自动推导模板参数（`max(10, 20)` 推导 `T = i32`），也可以用 `max$f64$(3.14, 2.71)` 显式指定。

### 11.2 类模板

```mio
template$T:typename$
class Box {
public:
    Box(val: T): value(val) {
    }
    T get() {
        return this.value;
    }
private:
    value: T;
};
```

实例化形式为 `Box$i32$`：`var b: Box$i32$ = Box$i32$(42);`

### 11.3 多参数与默认值

模板可以组合多个类型参数和值参数，并指定默认值。值参数在声明中的写法是 `名称: 类型 = 默认值`，在函数体内作为编译期常量使用：

```mio
template$T:typename, N:i32=100$
void hello_n() {
    var i: i32 = 0;
    for (i = 0; i < N; i = i + 1) {
        printf("hello %d\n", i);
    }
}
```

实例化时省略带默认值的参数，编译器会填充默认值（`hello_n$i32$()` 中 `N` 使用默认值 100）。

## 12. 命名空间

命名空间组织代码、避免名称冲突，可以嵌套。成员用 `::` 访问：

```mio
import "stdio";

namespace math {
    i32 add(a: i32, b: i32) {
        return a + b;
    }
    i32 sub(a: i32, b: i32) {
        return a - b;
    }
}

i32 main() {
    var x: i32 = math::add(10, 20);   # x = 30
    printf("%d\n", x);
    return 0;
}
```

> [!NOTE]
> 命名空间必须在文件顶层定义，不能出现在函数内部。

`::` 前缀还可以访问与局部变量同名的全局变量：

```mio
import "stdio";

var x: i32 = 10;

void foo() {
    var x: i32 = 20;
    printf("%d\n", ::x);   # 全局 x，输出 10
    printf("%d\n", x);     # 局部 x，输出 20
}

i32 main() {
    foo();
    return 0;
}
```

## 13. 宏与条件编译

### 13.1 定义宏

`@macro 名称` 定义一个宏，值是 1；`@macro 名称 值` 定义一个带整数值的宏（名称与值之间用空格分隔）：

```mio
@macro DEBUG
@macro VERSION 20260928
```

值必须是十进制数字。命令行 `-D DEBUG` / `-D VERSION=20260928` 的效果与在文件顶部写 `@macro` 相同。

### 13.2 条件编译

`@if`、`@elif`、`@else`、`@end` 根据宏的取值决定哪些代码参与编译，可以在任何地方出现，由词法分析处理：

```mio
import "stdio";

@macro DEBUG
@macro VERSION 20260928

i32 main() {
    @if DEBUG
        printf("DEBUG\n");
    @elif VERSION < 20260101
        printf("OLD\n");
    @elif VERSION >= 20260101
        printf("NEW\n");
    @else
        printf("UNKNOWN\n");
    @end
    return 0;
}
```

`@if` 后面是一个整数表达式：可以写整数、宏名（未定义的宏按 0 计算）、`+ - * /`、比较、`&& || !` 和括号。所以 `@if !NAME` 表示"NAME 未定义或值为 0"，`@if VERSION >= 20260101` 可以直接比较版本号。

编译器还预定义了一批系统宏，可以直接使用：`__MIO__`、`__MIO_VERSION__`（当前为 307）、`_WIN32`、`_WIN64`、`__linux__`、`__APPLE__`、`__LP64__`、`__x86_64__`、`__aarch64__` 等架构宏，以及 `__MIO_RELEASE__` / `__MIO_DEBUG__`（由 `--release` 决定）。

条件编译在词法分析之后、正式解析之前处理，因此被跳过分支中的语法错误不会报出。注意：当前版本不要在条件为假的分支中嵌套 `@if`，内层块的内容仍可能被编译（见[常见问题](FAQ)）。

### 13.3 防止重复引入

标准库头文件用条件编译做包含保护：

```mio
@if !STDIO
@macro STDIO
# ... 声明
@end
```

## 14. 标准库入门

### 14.1 字符串类 std::string

`std::string` 是带长度信息的字符串类，自动管理内存：

```mio
import "std";

i32 main() {
    var s: std::string = "hello";
    s += " mio";
    printf("%s\n", s.c_str());     # hello mio
    printf("%llu\n", u64(s.size()));   # 9
    printf("%d\n", s.contains("mio"));  # 1
    return 0;
}
```

### 14.2 区间迭代 std::Range

`std::Range` 表示整数区间，配合 `has_next()` / `next()` 迭代：

```mio
import "std";

i32 main() {
    var r: std::Range = std::Range(1, 5);   # 1 到 4
    while (r.has_next()) {
        printf("%d\n", r.next());
    }
    return 0;
}
```

### 14.3 数组与排序

`std` 提供 `sort`、`reverse` 等算法（模板函数，以指针 + 长度操作数组），以及 `Bitset` 位集：

```mio
import "std";

i32 main() {
    var arr: i32[5] = {5, 3, 4, 1, 2};
    std::sort(&arr[0], 5);       # 模板按实参推导出 T = i32
    for (var k: i32 = 0; k < 5; k = k + 1) {
        printf("%d ", arr[k]);   # 1 2 3 4 5
    }
    printf("\n");
    return 0;
}
```

### 14.4 stl — 容器与算法扩展库

`import "stl"` 提供命名空间 `stl`，里面有 `pair`、`Deque`、`PriorityQueue`、`BitSet`、`DSU`、`StringView` 等容器与字符串工具（`HashSet`、`HashMap` 目前还在完善中）：

```mio
import "stl";

i32 main() {
    var d: stl::Deque$i32$ = stl::Deque$i32$();
    d.push_back(1);
    d.push_back(2);
    var q: stl::PriorityQueue$i32$ = stl::PriorityQueue$i32$();
    q.push(5);
    printf("%d %d %llu\n", d.front(), q.top(), u64(d.size()));   # 1 5 2
    return 0;
}
```

完整的模块和函数清单参见[标准库参考](LibraryReference)。

## 15. 下一步

- 阅读[语言参考](LanguageReference)，了解每个语言特性的正式定义
- 阅读[标准库参考](LibraryReference)，查阅全部标准库内容
- 浏览[常见问题](FAQ)解决使用中的疑问
- 如果想为 mio 贡献代码，请阅读[开发文档](Development)。

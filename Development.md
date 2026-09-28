# 开发文档

本文档介绍 mio 编译器的内部实现，帮助开发者理解代码结构并贡献代码。

如果你想要语言的正式定义，请见[语言参考](LanguageReference)。

## 项目结构

```
mio/
├── src/
│   ├── token.hpp       # 词法单元定义
│   ├── lexer.hpp       # 词法分析器
│   ├── types.hpp       # 类型系统
│   ├── ast.hpp         # 抽象语法树
│   ├── parser.hpp      # 语法分析器
│   ├── semantic.hpp    # 语义分析（符号解析、模板实例化）
│   ├── compiler.hpp    # LLVM 代码生成与链接
│   ├── main.cpp        # 编译器入口（命令行解析）
│   ├── build.sh        # Linux/macOS 构建脚本
│   ├── build.ps1       # Windows 构建脚本
│   └── bundle_crt.ps1  # Windows CRT 库打包脚本
├── include/            # 标准库头文件
│   ├── stdio.mio
│   ├── string.mio
│   ├── stdlib.mio
│   ├── math.mio
│   ├── clib.mio
│   ├── std.mio
│   ├── stl.mio         # 容器与算法扩展库（命名空间 stl）
│   └── windows.mio     # windows.h 的 mio 翻译（实验性）
└── lib/                # 预编译库（发布时随编译器分发）
    └── windows/
        └── *.lib
```




## 编译流程


### 1. 词法分析（Lexer）

`lexer.hpp` 将源代码字符串转换为 Token 序列。

PS：提供单 Token 预读（`next()` / `peek()`）。

**关键功能：**

- 跳过空白字符和 `#` 注释行
- 识别标识符与关键字
- 识别数字：十进制、十六进制（`0x`）、浮点数（含小数点）
- 字符串与字符字面量，支持转义：`\n` `\t` `\r` `\\` `\"` `\'` `\0`
- 运算符：所有复合赋值、`&&` `||` `<<` `>>` `->` `::` `...` `$` 等
- `@` 指令：`@macro` `@if` `@elif` `@else` `@end`，在词法层处理（内部 Token 类型 `IK_AT_*`），未知指令产生错误 Token
- `is_template_instantiation()`：预读判断 `标识符 $ 类型 $ (` 是否为模板显式实例化调用。

**关键字表：**

```mio
import, extern, var, const, if, else, while, for,
break, continue, goto, return, enum, union, class,
namespace, public, private, protected, virtual, override,
static, operator, true, false, this, template,
typename, sizeof,
i8..i128, u8..u128, usize, isize, f32, f64, bool, char, void
```

`macro` 已不是关键字（`@macro` 取而代之），`typename` 既是模板参数的标记，也是类型别名声明（`typename 别名 = 类型;`）的关键字。

### 2. 类型系统（Types）

`types.hpp` 定义 Mio 语言的类型表示。

**MioType 结构：**

```cpp
class MioType {
    MioTypeKind kind;                          // 类型种类
    std::string name;                          // 类型名称（class/enum/union）
    int array_size;                            // 数组大小（0 表示未定长）
    int ref_count;                             // 引用叠加层数
    MioType* base_type;                        // 基类型（指针/引用/数组）
    std::vector<MioType*> param_types;         // 模板实参（class T<...>）
};
```

**类型种类（MioTypeKind）：**

- 基本类型：VOID, I8-I128, U8-U128, USIZE, ISIZE, F32, F64, BOOL, CHAR
- 复合类型：CLASS, ENUM, UNION, ARRAY, FUNC, POINTER, REFERENCE, RVALUE_REFERENCE

其中 `REFERENCE` 对应 `&T`，`RVALUE_REFERENCE` 对应 `&&T`。指针与引用是前缀形式（`*T`、`&T`），引用允许叠加（`&&&T` 通过 `ref_count` 计数）。

### 3. 抽象语法树（AST）

`ast.hpp` 定义所有 AST 节点类型。

**节点分类：**

| 分类 | 节点类型 |
|------|----------|
| 程序 | PROGRAM, IMPORT, NAMESPACE_IMPORT |
| 声明 | VAR_DECL, CONST_DECL, FUNC_DEF, TYPE_ALIAS |
| 类型定义 | CLASS_DEF, ENUM_DEF, UNION_DEF, NAMESPACE_DEF |
| 语句 | BLOCK, IF_STMT, WHILE_STMT, FOR_STMT, BREAK_STMT, CONTINUE_STMT, GOTO_STMT, LABEL_STMT, RETURN_STMT, EXPR_STMT |
| 表达式 | BINARY_EXPR, UNARY_EXPR, CALL_EXPR, INDEX_EXPR, MEMBER_EXPR, IDENT_EXPR, INT_LIT, FLOAT_LIT, STRING_LIT, BOOL_LIT, CHAR_LIT, ARRAY_LIT, CAST_EXPR, ASSIGN_EXPR, SIZEOF_EXPR, LITERAL_OP_EXPR |
| 高级 | TEMPLATE_DEF |

**辅助结构：**

- `TemplateParam` — 模板参数（类型参数 / 值参数，含默认值）
- `TemplateArg` — 模板实参（类型或常量表达式）
- `Param` — 函数参数（含默认值）
- `Field` — 类字段
- `Variant` — 枚举变体
- `UnionField` — 联合体字段
- `InitField` — 构造函数初始化列表项

### 4. 语法分析（Parser）

`parser.hpp` 采用递归下降解析，将 Token 序列转换为 AST。所有解析函数以 `parse_` 开头，`parse()` 循环解析顶层声明。

**表达式优先级（从低到高）：**

1. 赋值（`=` `+=` `-=` `*=` `/=` `%=` `&=` `|=` `^=` `<<=` `>>=`）
2. 逻辑或 `||`
3. 逻辑与 `&&`
4. 按位或 `|`
5. 按位异或 `^`
6. 按位与 `&`
7. 相等性 `==` `!=`
8. 关系性 `<` `>` `<=` `>=`
9. 移位 `<<` `>>`
10. 加减法 `+` `-`
11. 乘除模 `*` `/` `%`
12. 一元运算符 `-` `!` `~` `*` `&`（含引用类型）
13. 后缀（调用 `()`、下标 `[]`、成员 `.` / `->`、模板实例化 `$...$(...)`、字面量后缀 `5km`）
14. 主表达式（字面量、标识符、括号、数组、转换、sizeof）

注：

- `if` / `while` / `for` 的条件必须用括号括起来
- `for` 的初始化部分支持 `var` / `const` 声明
- 不以分号结尾的表达式语句构成隐式返回
- `goto` 目标标签形如 `:标签名`
- `class` 支持访问控制段、字段默认值、构造函数初始化列表、`virtual` / `override` / `static` 方法、纯虚函数（`= 0`）、嵌套类
- 运算符重载方法名形如 `operator+`、`operator[]`、`operator()`，字面量运算符形如 `operator""后缀`。

**导入解析：**

- 支持 `import 名称;`（自动补 `.mio`）和 `import "路径.mio";` 两种形式，可一次导入多个
- 搜索顺序：当前文件所在目录 → `-I` 指定路径
- 按规范化路径去重，递归解析被导入文件的内容
- 解析被导入文件时共享宏表。

**宏与条件编译：**

- `@macro 名称 [值]` 定义宏（默认值 1），命令行 `-D 名称[=值]` 在词法分析前注入；宏表为 `unordered_map<string,int>`，全编译单元共享
- `@if` / `@elif` / `@else` / `@end` 在 Token 层面选择代码块，条件是一个整数表达式（由 `tokenize_pp_expr` / `eval_pp_*` 递归下降求值，未定义宏按 0 处理）
- 未选中分支直接跳过 Token，不参与语法分析（其中的语法错误不会报出）

**模板解析：**

- `template$T:typename$` — 类型参数（简写 `T` 等价）
- `template$T:typename, len:i32=100$` — 值参数，支持默认值
- 类型位置的实例化：`Box$i32$`
- 调用位置的实例化：`f$f64$(...)`，实参可以是类型或常量表达式

### 5. 语义分析（Semantic）

`semantic.hpp` 主要负责类型检查与符号解析：

- **符号表**：函数、变量、类型的声明与引用解析，`::` 全局与命名空间限定
- **类型检查**：赋值兼容性、运算符操作数检查、函数调用实参匹配
- **类型别名**：`typeAliases` 表（`namespace::别名`、`类名::别名`），在裸名称位置展开别名并检测循环别名
- **函数指针**：`checkFuncPtrCall` 校验参数个数 / 类型与默认参数、变参规则，调用结果类型取函数类型的返回类型
- **模板实例化**：按实参组合实例化函数模板和类模板，生成特化版本并记录名称；值参数通过表达式替换（`exprSubst`）写入实例
- **数组字面量**：元素类型取首元素，推导 `T[N]`
- **sizeof**：结果类型为 `usize`
- **隐式返回检查**：非 void 函数体末尾必须存在可推导的返回值表达式
- **语句检查**：`loopDepth` 保证 `break` / `continue` 只在循环内出现，标签按函数收集并检查 `goto` 目标。

### 6. 代码生成（CodeGen）

`compiler.hpp` 将语义分析后的 AST 转换为 LLVM IR，并调用 LLD 链接器生成可执行文件。

**LLVM 集成：**

- 使用 `llvm::IRBuilder` 生成 IR
- 支持优化级别 -O0 到 -O3（LLVM 优化管线）
- 使用 LLD 的 coff / elf / macho 驱动链接

**类型映射：**

| Mio 类型 | LLVM 类型 |
|----------|-----------|
| i8 / u8 / char | i8 |
| i16 / u16 | i16 |
| i32 / u32 | i32 |
| i64 / u64 / isize / usize | i64 |
| i128 / u128 | i128 |
| f32 | float |
| f64 | double |
| bool | i1 |
| *T | pointer |
| T[N] | [N x T] 或 pointer（N = 0）|
| class | struct type |
| enum | i32 |
| union | struct type |
| `(参数,...)返回类型`（函数类型）| pointer（调用时经函数指针间接调用）|

**代码生成流程：**

1. `compiling()` — 主入口：编译 + 可选链接
2. `genProgram()` — 遍历顶层声明
3. `genFuncDef()` / `genClassDef()` — 函数与类型定义
4. `genExpr()` — 表达式代码生成
5. `emitLLVM()` / `emitAssembly()` / `emitObject()` — 输出中间产物
6. `linkExecutableFiles()` — 调用 LLD 链接

**虚函数表（vtable）：**

- 为包含虚函数的类生成 vtable 结构
- 构造函数中初始化 vtable 指针
- 虚调用通过 vtable 间接调用实现运行时多态。

**名称修饰：**

- 命名空间成员：`namespace::name`
- 全局变量访问：`::name`
- 类方法：`类名::方法名`（构造函数按参数签名继续拼接，运算符附带参数类型）
- 模板实例化：`name_Type1_Type2_...`

**缓存机制：**

- `--release` 模式启用目标文件缓存
    - `base_name.o` 存在且源文件 mtime 未变化时直接复用，输出 `[cache] using cached object file 'hello.o'`
    - 链接输入可以是 `.o`、`.ll`、`.s`、`.lib` / `.a`，`main.cpp` 根据扩展名分派。

### 7. 编译器入口（main.cpp）

- 解析命令行：`-o` `-I` `-D` `-S` `-c` `-O0..3` `--release` `-l` `-static` `-v/--version` `-h/--help`
- 多个 `.mio` 输入：逐个编译为 `.o` 再统一链接
- Windows 默认链接 MSVC CRT 库（`libcmt`、`libvcruntime`、`ucrt`、`kernel32` 等）与 `compiler_rt.builtins`
- 自动定位编译器目录下的 `include/` 与 `lib/`（支持 `../` 相对布局）
- 顶层 `try/catch` 捕获 `std::exception` 与未知异常，输出 `fatal error`。

## 内存管理

| 对象 | 管理方式 |
|------|----------|
| AST 节点 | `new` / `delete`，析构函数递归释放子节点 |
| MioType | `new` / `delete`，析构函数递归释放基类型与模板参数 |
| Token | `tok_new` / `tok_free` |
| 字符串 | `mioStrndup` / `malloc` / `free` |

## 错误处理

- **词法分析**：未知字符或未知 `@` 指令生成 `TOK_ERROR`
- **语法分析**：`g_error_count` 计数，错误格式 `文件名:行:列: error: 消息`
- **语义分析**：类型不匹配、重复声明、非法重写等错误同样按上述格式输出
- **代码生成**：`error()` 输出错误信息
- **入口**：捕获 `std::exception` 等异常，输出 `fatal error: ...` 并以非零码退出

## 构建

### Linux/macOS

```bash
g++ -std=c++17 -o mioc src/main.cpp -lLLVM
```

或使用 `src/build.sh`。

### Windows

```powershell
# 使用 build.ps1
.\src\build.ps1

# 打包 CRT 库（发布分发时使用）
.\src\bundle_crt.ps1
```

### 依赖

- C++17 兼容编译器
- LLVM 22.1.x（含 LLD）
- Windows 构建需要 MSVC 运行时库（Powered by`bundle_crt.ps1`）

## 贡献指南

1. 遵循现有代码风格：Tab 缩进（即无空格）、紧凑格式
2. 修改后编译并运行测试用例验证
3. 确保跨平台兼容性（Windows / Linux / macOS）
4. 涉及语法或行为变更时，请同步更新本 Wiki 的[语言参考](LanguageReference)与[教程](Tutorial)
5. *推荐提交前在 [Releases](https://github.com/mioLanguage/mio/releases) 对应的版本号下说明变更。

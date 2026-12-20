# 使用文档

本文介绍 mio 编译器的安装与使用。阅读本文前建议先通读 [语言简介](Introduction)。

## 安装

### 下载预编译二进制文件

访问 [Releases](https://github.com/mioLanguage/mio/releases) 页面下载对应平台的二进制文件。

> [!NOTE]
> 如果遇到依赖库缺失问题，建议从源代码编译。

### 从源代码编译

**环境要求：** C++17 兼容编译器（GCC / Clang / MSVC）、LLVM 22（含 LLD），以及构建所需的 zlib、zstd 和 libxml2 开发库。

```bash
bash mioc/build.sh
```

Windows 下可以在仓库根目录运行 `.\mioc\build.ps1`。构建产物写入 `bin/mioc`（Windows 为 `bin/mioc.exe`）。

## 命令行选项

```bash
mioc <input...> [选项]
```

**输入文件**可以是：

- `.mio` — mio 源文件（编译）
- `.o` / `.lib` — 目标文件或库（直接链接）
- `.ll` — LLVM IR（先汇编为对象再链接）
- `.s` — 汇编代码（先汇编为对象再链接）

| 选项 | 说明 |
|------|------|
| `-o <file>` | 指定输出文件（.ll/.s/.o/.exe 或无扩展名）|
| `-S` | 生成汇编文件（.s）|
| `-c` | 仅编译为目标文件（.o），不链接 |
| `-I <path>` | 添加头文件搜索路径 |
| `-D <macro>[=<value>]` | 定义宏，值为整数（如 `-D DEBUG` 或 `-D VERSION=20260928`）|
| `-l <lib>` | 链接库（如 `-lstdmio -lm`）|
| `-static` | 静态链接（无 DLL 依赖）|
| `-O0` | 不优化 |
| `-O1` | 基本优化 |
| `-O2` | 标准优化（`--release` 默认）|
| `-O3` | 激进优化 |
| `--release` | 发布模式（启用 `-O2` 和缓存）|
| `-v` / `--version` | 显示版本信息 |
| `-h` / `--help` | 显示帮助信息 |

## 使用示例

### 编译并运行

```bash
# 编译（自动生成同名可执行文件）
mioc hello.mio

# 指定输出文件
mioc hello.mio -o hello.exe

# 运行
./hello.exe
```

### 生成中间产物

```bash
# 生成 LLVM IR
mioc hello.mio -o hello.ll

# 生成汇编
mioc hello.mio -S

# 生成目标文件（不链接）
mioc hello.mio -c
```

### 多文件编译

多个 `.mio` 源文件会被分别编译为目标文件，再统一链接为一个可执行文件：

```bash
# 将 a.mio 和 b.mio 编译并链接为 a.exe
mioc a.mio b.mio

# 与已有的目标文件、库一起链接
mioc main.mio libfoo.o -o app.exe
```

### 优化和发布

```bash
# 指定优化级别
mioc hello.mio -O2

# 发布模式（-O2 + 缓存）
mioc hello.mio --release

# 静态链接
mioc hello.mio -static
```

### 头文件和宏

```bash
# 添加头文件路径
mioc hello.mio -I ./include

# 定义宏
mioc hello.mio -D DEBUG

# 链接自定义库
mioc hello.mio -lmylib
```

## 输出格式检测

编译器根据输出文件扩展名自动判断输出格式：

| 扩展名 | 输出格式 |
|--------|----------|
| `.ll` | LLVM IR |
| `.s` | 汇编代码 |
| `.o` | 目标文件 |
| `.exe` | 可执行文件 |

## 缓存机制

使用 `--release` 模式时，编译器会缓存生成的 `.o` 文件。如果源文件未修改，将直接使用缓存的目标文件，跳过编译步骤。

```bash
# 首次编译（生成缓存）
mioc hello.mio --release

# 第二次编译（使用缓存，跳过编译）
mioc hello.mio --release
# 输出: [cache] using cached object file 'hello.o'
```

## 库链接

### 默认链接

编译器按平台自动链接运行时库：

- **Windows**：MSVC CRT 运行时（`libcmt`、`libvcruntime`、`ucrt` 等）以及 `kernel32` 等系统库
- **所有平台**：`compiler_rt.builtins`（编译器内置运行时）

其余库需要显式使用 `-l` 指定。

### 库搜索路径

编译器按以下顺序搜索库文件：

**Windows：**
1. `<compiler_dir>/lib/<name>.lib`
2. `<compiler_dir>/../lib/<name>.lib`
3. `<compiler_dir>/lib/windows/<name>.lib`
4. `<compiler_dir>/../lib/windows/<name>.lib`

**Linux/macOS：**
1. `<compiler_dir>/lib/lib<name>.a`
2. `<compiler_dir>/../lib/lib<name>.a`

其中 `<compiler_dir>` 是 `mioc` 可执行文件所在目录。

### 标准库位置

编译器会查找 `mioc` 可执行文件附近的 `include/` 目录（或 `../include/`），其中的标准库文件（`stdio.mio`、`string.mio`、`stdlib.mio`、`math.mio`、`clib.mio`、`std.mio`、`stl.mio`、`windows.mio`）会自动加入头文件搜索路径，因此 `import "std";` 等语句无需额外配置。

## 平台支持

| 平台 | 可执行格式 | 库格式 |
|------|-----------|--------|
| Windows | `.exe` | `.lib` |
| Linux | `.exe` | `.a` |
| macOS | `.exe` | `.a` |

## Hello World

```mio
import "stdio";

i32 main() {
    printf("Hello, mio!\n");
    return 0;
}
```

编译并运行：

```bash
mioc hello.mio
./hello.exe
# 输出: Hello, mio!
```

# Carico 使用指南

Carico 是 Mio 的包管理器。它安装依赖、解析并锁定项目依赖版本，也可以在安装包时编译包声明的命令行程序。

## 安装与环境

安装 `carico` 和 Mio 编译器 `mioc` 后：

- 将 Carico 安装命令的目录加入 `PATH`：Linux/macOS 为 `~/.carico/bin`，Windows 为 `%USERPROFILE%\.carico\bin`。
- Carico 编译包提供的命令行程序时会调用 `mioc`。请把 `mioc` 放在 `carico` 旁边，或确保 `mioc` 已加入 `PATH`。

## 项目清单

项目在根目录使用 `carico.toml` 声明元数据和依赖；发布包也可在包根目录放置该文件来声明可执行目标。下面是一个应用清单：

```toml
[package]
name = "hello-app"
version = "0.1.0"

[dependencies]
text-utils = "^1.2.0"
```

`[package]` 中的名称和版本是项目元数据；`[dependencies]` 中每个键是包名，字符串值是版本要求。包依赖关系由注册表中的版本记录提供。项目依赖也可写成包含 `version` 字段的表：

```toml
[dependencies.text-utils]
version = ">=1.2.0,<2.0.0"
```

支持精确版本及 `^`、`~`、`>`、`>=`、`<`、`<=` 约束；逗号分隔的多个条件需同时满足。例如 `^1.2.0` 表示不低于 `1.2.0` 且低于 `2.0.0`。省略版本要求时，Carico 会选择注册表中最新的非 yanked 版本。

## 常用工作流

```sh
# 在当前项目添加依赖，并立即解析、安装
carico add text-utils@^1.2.0

# 安装当前 carico.toml 中声明的依赖
carico install

# 构建项目（需要 carico.toml）
carico build src/main.mio

# 构建并运行
carico run src/main.mio

# 从当前清单移除依赖
carico remove text-utils
```

`add` 会将解析出的具体版本写入 `carico.toml`，并安装该包及其依赖。`install <name>[@version]` 可在任意目录单独安装指定包，不要求当前目录有项目；不带包名的 `install` 则安装当前项目清单中的依赖。`remove`/`rm` 只修改清单，不会立即删除全局缓存中的包。

`add` 和 `install` 负责更新清单或安装包，不创建项目 lock；项目 lock 由 `build` 或 `run` 在解析依赖时生成或更新。

## Lock 文件与构建

`carico build` 和 `carico run` 必须从包含 `carico.toml` 的项目目录运行，并至少提供一个编译器输入文件。它们会：

1. 读取项目清单和根目录的 `carico.lock`。
2. 如果 lock 与清单依赖约束相符，复用其中记录的解析版本；否则重新解析并写入 lock。
3. 下载或复用已安装的依赖、检查包声明的 Mio 版本，并将包路径作为 `--extern` 参数传给 `mioc`。
4. `run` 在成功构建后启动生成的程序。应提供 `.mio` 输入以便推导输出文件名，或用 `-o` 指定输出路径。

`carico.lock` 属于项目，位于项目根目录；全局安装的包不会各自保存 lock 文件。建议将项目的 `carico.lock` 与源码一起提交，以便团队和 CI 使用相同的依赖版本。独立 `carico install <package>` 只安装全局包，不创建项目 lock。

## 子包

注册表可以为包声明可选子包。安装时可选择一个或多个子包，或者启用全部：

```sh
carico install text-utils --enable tokenizer
carico install text-utils --enable tokenizer --enable formatter
carico install text-utils --enableall
```

## 包提供的命令行程序

发布包可在包根目录的 `carico.toml` 中声明一个或多个 `[[bin]]`：

```toml
[[bin]]
name = "text-format"
path = "src/format.mio"

[[bin]]
name = "text-check"
path = "src/check.mio"
```

`path` 相对于包根目录，必须指向包内现有的 Mio 源文件；绝对路径和含有 `..` 的路径会被拒绝。安装时 Carico 使用 `mioc` 将每个目标编译到 `~/.carico/bin`（Windows 为 `%USERPROFILE%\.carico\bin`）。命令名会转换为小写，允许字母、数字、点、下划线和连字符。

如果两个包提供了同名命令，或目标位置已经存在其他程序，安装会失败。确认替换目标后，可显式使用 `--force` 覆盖：

```sh
carico install text-utils --force
carico add text-utils --force
carico build --force src/main.mio
carico run --force src/main.mio
```

## 注册表镜像与全局目录

```sh
# 查看当前注册表
carico mirror

# 设置默认镜像
carico mirror https://example.com/registry/
```

`CARICO_REGISTRY` 环境变量优先于用户配置；未设置时，Carico 使用默认注册表 `https://miolanguage.github.io/mp/packages/`。主要全局路径如下：

| 路径 | 用途 |
|---|---|
| `~/.carico/packages/` | 解包后的包目录 |
| `~/.carico/bin/` | 包提供的命令行程序 |
| `~/.carico/packages.json` | 全局已安装包及命令归属索引 |
| `~/.carico/config.json` | 用户级注册表镜像配置 |

Windows 上 `~` 对应 `%USERPROFILE%`。

## 向 Carico 报告问题

- 使用 `carico --help` 查看命令概要，`carico --version` 查看版本。
- 报告问题时附上操作系统、Carico 和 Mio 版本、相关清单片段、执行命令及完整错误信息。
- 请不要在公开 issue 中贴出访问令牌、私有仓库凭证或其他秘密。
- 代码和包注册贡献流程见 [[Contributing|贡献指南]]。

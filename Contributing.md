# 贡献指南

欢迎为 Mio 编译器、Carico、标准库、包注册表和文档贡献代码或反馈。较大的改动建议先通过 issue 讨论，以便确认范围和实现方向。

## 参与方式

### Mio 主仓库

适用于编译器、Carico、标准库及 Wiki 文档的修复或改进：

1. 在 [mioLanguage/mio](https://github.com/mioLanguage/mio) 中查找相关 issue；没有对应问题时，先新建 issue 描述现象或提议。
2. Fork 仓库并创建用途明确的分支。
3. 保持改动聚焦，沿用所在目录的格式和命名方式。
4. 添加或更新与行为变更直接相关的测试；文档、语法和示例应与实现保持一致。
5. 构建受影响组件并运行适用测试。Carico 可从仓库根目录运行 `bash carico/build.sh`；mioc 构建说明和依赖见主仓库的 [`mioc/README.md`](https://github.com/mioLanguage/mio/blob/main/mioc/README.md)。
6. 提交 PR，说明问题、解决方案、验证命令和可能影响的兼容性。

编译器改动请尽量考虑 Linux、macOS 和 Windows；如果未能在某个平台验证，请在 PR 中明确说明。修改语法或编译行为时，请同步更新 [语言参考](LanguageReference)、[教程](Tutorial) 和必要的示例。

### 向默认包注册表添加 Mio 包

默认注册表的数据仓库是 [mioLanguage/mp](https://github.com/mioLanguage/mp)。向该仓库提交 PR 前，请准备一个可下载的 `.miopkg` 包文件，并在相应分片索引中添加版本记录。

注册表按包名分片。例如 `winapi` 的索引路径为 `packages/wi/na/pi/winapi.jsonl`。索引是 JSON Lines 文件：每行是一个 JSON 对象，`_meta` 可提供下载地址模板，后续每行描述一个版本。示例：

```json
{"_meta":{"author":"Your Name","dl":"https://example.com/releases/{version}/my-package-{version}.miopkg"}}
{"name":"my-package","vers":"1.0.0","deps":{},"cksum":"<package-file-sha256>","subp":{},"yanked":false,"mio_version":">=3.8.1"}
```

字段说明：

- `name`：与索引文件名一致的小写包名。
- `vers`：发布的包版本。已有版本不要覆盖成不同内容。
- `cksum`：下载的 `.miopkg` 文件的 SHA-256 十六进制校验值；Carico 安装时会验证它。
- `deps`：依赖名到版本约束的映射，例如 `{"text-utils":"^1.2.0"}`。
- `subp`：可选子包名称映射；归档根目录需包含相应的 `<name>.miopkg` 子包文件。
- `yanked`：是否禁止解析器选择该版本。
- `mio_version`：可选的兼容 Mio 版本约束。
- `_meta.dl`：可选下载 URL 模板，Carico 会将其中的 `{version}` 替换为 `vers`。未提供时使用注册表默认下载路径。

若包需要声明命令行程序，归档根目录必须包含 `carico.toml`，且其中的 `[[bin]]` 路径必须对应归档内的 Mio 源文件。包依赖关系应记录在注册表版本行的 `deps` 字段中。声明子包时，包归档还要在根目录包含 `<name>.miopkg`，Carico 会将其解压到 `subp/<name>/`。提交前请核对下载链接、SHA-256、依赖约束和包内路径。

向 `mp` 提交 PR 时，说明包用途、源代码或项目主页、版本和测试方式。不要提交令牌、私钥或其他凭证；下载地址应当可供 Carico 无交互访问。

## Pull request 检查清单

- [ ] PR 范围清晰，关联 issue（如有）。
- [ ] 代码变更通过适用的构建和测试；未验证的平台已注明。
- [ ] 语言/命令行为变化已同步更新文档与示例。
- [ ] 注册表条目中的下载文件、版本、校验和及依赖约束相互匹配。
- [ ] 未包含个人凭证或其他敏感信息。

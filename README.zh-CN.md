# Megaloogle

Megaloogle 是 Lean 4 的本地定理检索与前提推荐工具。它结合源码全文搜索、Lean 解析出的引用和证明依赖图，帮你从数学关键词找到可用的声明与调用示例。

[English](README.md) · [查询指南（英文）](docs/usage.md) · [参与开发](CONTRIBUTING.md)

索引保存在当前项目里。普通查询无需启动服务器或 Lean 进程，也无需模型和 API 密钥。

## 从一份小证明开始

准备 Rust 1.91+ 和 Cargo、支持 JSON 与 FTS5 的系统 SQLite 3.38+，以及由 Elan 管理的 Lean 4.36.0。
macOS 上可通过 Xcode Command Line Tools 获取系统库和链接器。
[示例](examples/Doubles/Basic.lean)无需下载其他 Lean 包。如果尚未安装指定工具链，先运行
`elan toolchain install leanprover/lean4:v4.36.0`。

在本仓库根目录构建命令行工具，进入示例项目后编译证明并创建索引。

```sh
cargo build --release --locked --offline
export SEARCH="$PWD/target/release/megaloogle"
cd examples
lake --no-cache build
"$SEARCH" build
"$SEARCH" find multiplication --context
"$SEARCH" show Doubles.twice_eq --full --at Check
```

最后一条命令会显示完整类型，并在 [Check.lean](examples/test/Check.lean) 中定位实际使用这条定理的策略。输出中应包含以下内容。

```text
Doubles.twice_eq (n : Nat) : Doubles.twice n = 2 * n
example RHS test/Check.lean:5
exact Doubles.twice_eq n
```

在同一终端继续查看调用示例、声明依赖、相似证明和当前目标可尝试的前提。

```sh
"$SEARCH" uses Doubles.twice_eq --examples
"$SEARCH" deps Doubles.twice_zero
"$SEARCH" similar Doubles.twice_zero
"$SEARCH" suggest --at Check --goal 'Doubles.twice n = 2 * n' --context
```

## 用于自己的项目

保持 `SEARCH` 指向可执行文件的绝对路径。进入可信且包含 `lean-toolchain` 的 Lake 项目根目录，
按项目原有方式编译依赖和调用方，然后执行 `"$SEARCH" build`。修改或重新编译后重复此命令。
首次索引 Mathlib 可能需要一些时间，后续会增量更新。

- `branch` 表示本项目，`upstream` 默认识别 `.lake/packages/mathlib` 中的 Mathlib。
  只查本项目时，在建索引和查询时都加上 `--scope branch`。
- 自定义源码目录或其他依赖可通过 [megaloogle.roots](docs/usage.md#project-layout) 指定，无需添加 Lake 依赖。
- 仅凭源码搜到的声明可能只有短名。最新的 `.ilean` 文件能提供完整名称和引用信息。
  看到 `STALE` 时，重新编译相关模块并刷新索引。
- `show --full` 和 `match` 会调用 Lean，只在可信项目上使用，匹配表达式也要来自可信来源。
  引用可能只出现在命题陈述里，推荐结果仍需放回目标证明中检查。

[查询指南](docs/usage.md)介绍更多参数、排序限制和可选的 Megalurbo 加速。
已在 macOS arm64 和 Lean 4.36.0 下测试。

[MIT 许可证](LICENSE) · [引用信息](CITATION.cff)

# study-rust

一个用于学习 Rust 的最小示例项目，包含最基本的构建、运行与测试流程。

## 你可以学到什么

- 使用 `cargo` 管理 Rust 项目
- 编译、运行与测试的基础命令
- 初步理解 Rust 项目的目录结构

## 环境要求

- Rust 工具链（推荐使用 `rustup` 安装）
- Cargo（随 Rust 工具链一起安装）

如果尚未安装，可以参考官方安装方式：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## 目录结构

```
.
├── Cargo.toml
└── src
	└── main.rs
```

## 开始使用

### 构建

```bash
cargo build
```

### 运行

```bash
cargo run
```

### 测试

```bash
cargo test
```

## 常见问题

### 构建很慢怎么办？

首次构建会下载依赖并编译标准库，属于正常现象。后续增量编译会明显加快。

### 如何清理构建产物？

```bash
cargo clean
```

## 下一步建议

- 在 `main.rs` 中尝试添加函数并练习所有权与借用
- 新建 `lib.rs` 练习创建库 crate
- 为关键逻辑添加单元测试
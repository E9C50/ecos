# ECOS - Embedded Operating System in Rust

这是一个用 Rust 编写的嵌入式操作系统学习项目，旨在通过实践学习操作系统的基本原理和 Rust 语言在系统编程中的应用。

## 项目概述

ECOS (Embedded Operating System) 是一个简单的操作系统内核，它展示了如何使用 Rust 语言编写操作系统核心组件。该项目专注于：

- 不使用标准库（`#![no_std]`）的环境下的系统编程
- VGA 文本模式下的输出实现
- 内存和硬件访问的基础知识
- 操作系统内核的构建和引导过程

## 技术特点

- **Rust 语言**: 利用 Rust 的内存安全性和零成本抽象特性
- **无标准库**: 完全在 `#![no_std]` 环境下运行
- **VGA 输出**: 实现了基本的 VGA 文本缓冲区写入功能
- **自定义目标**: 使用自定义 JSON 目标配置文件构建裸机应用程序
- **格式化输出**: 实现了 `print!` 和 `println!` 宏

## 项目结构

```
src/
├── main.rs          # 内核入口点
├── vga_buffer.rs    # VGA 文本缓冲区实现
Cargo.toml           # 项目依赖配置
x86_64-ecos.json     # 自定义目标配置文件
```

## 核心组件

### VGA 文本缓冲区

VGA 文本缓冲区实现位于 [src/vga_buffer.rs](src/vga_buffer.rs)，提供了以下功能：

- VGA 颜色码和字符表示
- 屏幕字符缓冲区管理
- 文本输出和格式化支持
- 滚动和换行处理

### 内核入口点

内核入口点在 [src/main.rs](src/main.rs) 中定义，包含：

- `#![no_std]` 和 `#![no_main]` 属性
- `_start()` 函数作为程序入口
- panic 处理函数

## 构建和运行

要构建此项目，需要安装 Rust 工具链和相关组件：

```bash
# 安装必要的工具链
rustup component add llvm-tools-preview
rustup component add rust-src

# 构建项目
cargo build --target x86_64-ecos.json

# 运行项目（需要 QEMU）
cargo run --target x86_64-ecos.json
```

## 学习目标

本项目旨在帮助学习以下操作系统和 Rust 编程概念：

1. 裸机编程（Bare-metal programming）
2. 内存映射和硬件访问
3. 中断处理基础
4. 内存管理概念
5. 进程和任务调度基础
6. 文件系统基础概念

## 依赖项

- [bootloader](https://crates.io/crates/bootloader): 简化内核引导过程
- [volatile](https://crates.io/crates/volatile): 提供 volatile 内存访问语义
- [spin](https://crates.io/crates/spin): 提供自旋锁实现
- [lazy_static](https://crates.io/crates/lazy_static): 支持延迟求值的静态变量

## 许可证

本项目仅供学习和教育目的使用。

## 学习资源

该项目基于以下学习资源开发：
- [Writing an OS in Rust](https://os.phil-opp.com/) 系列博客
- Rust 语言官方文档
- 操作系统设计与实现相关教材
<div align="center">

<img src="assets/logo/rushwind-icon.svg" alt="RushWind Toolkit · 疾风" width="128">

# RushWind Toolkit · 疾风

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.81+-DEA584?logo=rust)](https://www.rust-lang.org/)
[![last commit](https://img.shields.io/github/last-commit/tx7do/rushwind-toolkit?label=last%20commit&color=8A8A2E)](https://github.com/tx7do/rushwind-toolkit/commits)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-2EA043)](https://github.com/tx7do/rushwind-toolkit/pulls)
[![CI](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml)

**中文** | [English](./README_en.md) | [日本語](./README_ja.md)

**RushWind 生态工具箱——`rush` CLI + `rush-gen` 核心库 + `rush-ui` 桌面壳。**

</div>

---

[RushWind](https://github.com/tx7do/rushwind)（Rust 微服务框架）与
[rushwind-admin](https://github.com/tx7do/rushwind-admin)（契约驱动的管理后台脚手架）
的开发链里，有一批真实存在、且 RushWind 侧没有对应物的缺口。本仓只补这些，不做全家桶：

- **不重复框架侧的生成**：契约与路由生成已由 `build.rs` 里的 rushwind-gen-http 覆盖
  （proto 进来，路由表、错误映射、服务 trait 出去，零手写）；
- **不重复 cargo 生态**：watch 与交叉编译交给现有工具。

本仓补的缺口：

- **实体后端全链生成**——[`rush gen entity`](./docs/rush-gen-entity.md)：proto 双面 +
  SeaORM 实体 + repo + service 实现 + 注册点 + 清单重建，一次命令拿到可编译骨架；
- **前端 CRUD 页面组生成**——[`rush gen pages`](./docs/rush-gen-pages.md)：
  React / Vben / Element 三栈，模板以各栈仓内真实页链为基准；
- **一圈配套**：下游接管（[adopt](./docs/rush-adopt.md)）、契约清单
  （[manifest](./docs/rush-manifest.md)）、数据库内省（[db-pull](./docs/rush-db-pull.md)）、
  项目脚手架（[new](./docs/rush-new.md)）、差分台架
  （[testbed](./docs/rush-testbed.md)）、环境体检（[doctor](./docs/rush-doctor.md)）。

## 安装

```shell
cargo install --git https://github.com/tx7do/rushwind-toolkit rush-cli
```

## 快速开始

**一分钟体验脚手架**（memory 变体，零外部依赖）：

```shell
rush new my-server && cd my-server && cargo run
# 按提示 curl /health、/wired、/items
```

**在 rushwind-admin 下游仓全链生成一个实体**（后端 + 前端 + 菜单）：

```shell
rush gen entity widget --field code:string --field label:string --code-field code
rush gen pages widget
```

每条命令的语义、生成物清单与注意事项见[命令文档](#命令)。

## 命令

| 命令 | 说明 |
|:---|:---|
| [`rush adopt`](./docs/rush-adopt.md) | 把 rushwind-admin 快照从「上游镜像」接管为下游自有仓（重建双 MANIFEST + 剥离 CI 同步门禁） |
| [`rush manifest`](./docs/rush-manifest.md) | 校验 / 重建 / watch proto 与 react 两个同步面的 sha256 清单 |
| [`rush db-pull`](./docs/rush-db-pull.md) | 连部署库内省表结构，反推 `.rush/*.json` 实体规格 |
| [`rush gen entity`](./docs/rush-gen-entity.md) | 领域实体后端全链生成（proto 双面 + 实体 + repo + service + 注册） |
| [`rush gen pages`](./docs/rush-gen-pages.md) | 前端 CRUD 页面组生成（React / Vben / Element 三栈） |
| [`rush gen undo`](./docs/rush-gen-undo.md) | 按规格文件回滚一个实体的全部生成物（数据库表不动） |
| [`rush new`](./docs/rush-new.md) | 新项目脚手架（memory / sqlite / postgres 三变体 + 外部模板整树拷贝） |
| [`rush testbed`](./docs/rush-testbed.md) | 差分台架编排与 JSONL 报告摘要（绝不代启 docker） |
| [`rush doctor`](./docs/rush-doctor.md) | 环境体检：工具箱全链的外部依赖一次探明 |

全局 `--json`：所有报告以 JSON 输出，机器可读。

## 仓库结构

```
rushwind-toolkit/
├── crates/
│   ├── rush-cli/     # `rush` 可执行入口（clap 命令面）
│   └── rush-gen/     # 核心库：adopt + 清单双算法 + 实体链/页面生成 + 脚手架 + 台架
├── apps/
│   └── rush-ui/      # 桌面壳（Tauri 2，同进程直调 rush-gen；workspace exclude）
└── docs/             # 命令深文档（见上表链接）
```

核心库与 CLI 分离：`rush-ui` 桌面壳直接复用 `rush-gen`，不经过 CLI。

## 相关仓库

- [rushwind](https://github.com/tx7do/rushwind) — Rust 微服务框架本体
- [rushwind-admin](https://github.com/tx7do/rushwind-admin) — 契约驱动的管理后台脚手架

## License

[MIT](./LICENSE)

<div align="center">

**其疾如风。**——《孙子兵法 · 军争篇》

</div>

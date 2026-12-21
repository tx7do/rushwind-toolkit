# `rush new` —— 新项目脚手架

```shell
rush new my-server && cd my-server && cargo run
```

内嵌模板自包含：rushwind git 依赖钉在与 rushwind-admin 一致的 rev，一个 YAML 文档组装
存储、自动 CRUD 边（`/items`）和 HTTP 服务器——`cargo run` 后按提示 `curl /health`、
`/wired`、`/items` 即可体验全链。

## 存储变体

`--storage memory|sqlite|postgres`（缺省 memory）：

- **memory**：开箱即跑，零外部依赖；
- **sqlite**：内嵌 SQLite（单连接 `:memory:`），开箱即跑且有真实落库；
- **postgres**：SeaORM 动态仓库（`SeaRepo::connect` + 启动建表），DSN 在
  `storage.settings.url`。

三个变体都做过实跑验证（postgres 变体在独立 Postgres 容器上验证了 CRUD 与落库持久化）。

## 外部模板

`--template <dir>` 可换成任意外部模板（如 rushwind 仓的 `examples/bootstrap-demo`）：
整树拷贝（跳过 `.git` / `target`），并按模板 Cargo.toml 的包名做 token 重命名（含下划线
变体）；非文本文件字节级原样。给出 `--template` 时 `--storage` 被忽略。

## 参数

| 参数 | 说明 |
|:---|:---|
| `--dir <DIR>` | 目标父目录（缺省 `.`） |
| `--storage <memory|sqlite|postgres>` | 内嵌模板存储变体（缺省 memory） |
| `--template <DIR>` | 外部模板目录（缺省用内嵌模板） |
| `--no-git` | 不执行 git init |
| `--dry-run` | 只报告不落盘 |

# `rush db-pull` —— 数据库内省反推实体规格

连部署库（postgres / sqlite）内省表结构，反推 `.rush/<name>.json` 实体规格——
[`gen entity --regen`](./rush-gen-entity.md) 与 [`gen pages`](./rush-gen-pages.md) 的
字段输入。

## 用法

```shell
rush db-pull --dsn postgres://localhost/rushwind_admin   # 全部非系统表
rush db-pull --table sys_widgets --table sys_dict_types  # 只拉指定表
rush db-pull --dry-run                                    # 只报告不落盘
```

## 行为

- 原生 enum 标签零基映射（PG enum → `enum(...)` 规格），拒译列进 skipped 明细；
- PG 的 schema 用 `--schema` 指定（缺省 `public`），sqlite 忽略；
- DSN 缺省读 `DATABASE_URL` 环境变量；
- 规格落目标仓的 `.rush/` 目录，应提交进仓。

## 参数

| 参数 | 说明 |
|:---|:---|
| `--dsn <DSN>` | 数据库 DSN（`postgres://…` 或 `sqlite://…`，env `DATABASE_URL` 可替） |
| `--schema <NAME>` | PG 的 schema（sqlite 忽略，缺省 `public`） |
| `--table <NAME>` | 只拉这些表（可重复；缺省拉全部非系统表） |
| `--repo <dir>` | 仓库根目录（规格落 `.rush/`，缺省 `.`） |
| `--dry-run` | 只报告不落盘 |
| `--json` | 结构化输出 |

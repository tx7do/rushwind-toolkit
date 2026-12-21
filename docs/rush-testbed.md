# `rush testbed` —— 差分台架编排与报告摘要

把 `backend/testbed/README` 的三步运行手册收敛成命令。

**容器纪律**：Go 参照侧跑在 docker 差分栈里，rush 绝不代启——Go 端点不可达时直接报错
并给出手动指令（`cd backend/testbed && docker compose up -d --build`）。

## 用法

```shell
rush testbed run     # 构建 → 拉起 Rust 侧（:7788）→ 执行 admin-diff 回放 → 摘要报告
rush testbed report  # 离线摘要一份 JSONL 报告（缺省 backend/testbed/reports/report.jsonl）
```

## `run` 的编排

预检语料/豁免集/两侧 crate 在位 → Go 端点预检（不可达即停）→ Rust 端点不可达则
`cargo build` 并拉起 admin-api、等待就绪 → 以仓内默认参数执行回放器
（`--go` / `--rust` / `--corpus` / `--exemptions` / `--out`）→ 回收拉起的进程
（`--keep-server` 保留）→ 透传回放器退出码并摘要报告。

其他参数：`--wait <secs>` 拉起后的就绪等待秒数（缺省 60）；`--skip-build` 跳过
`cargo build`（二进制已就绪时）。

## `report` 的摘要

- verdict 直方图（Ok / Fail / Exempt / Pending / Unreachable）
- class × verdict 矩阵
- 超豁免分歧（Fail）清单附分歧证据
- 不可达案例清单

评审差分报告不用再肉眼扫 JSONL。

## 参数

| 参数 | 说明 |
|:---|:---|
| `--repo <dir>` | rushwind-admin 仓库根目录（缺省 `.`） |
| `--go` / `--rust` | Go 参照侧 / Rust 复刻侧端点（各有仓内默认值） |
| `--wait <secs>` | 拉起 Rust 侧后的就绪等待秒数（缺省 60） |
| `--keep-server` | 回放后保留拉起的 admin-api 进程 |
| `--skip-build` | 跳过 cargo build（二进制已就绪时） |
| `--file <PATH>` | `report` 子命令的报告文件（缺省 `backend/testbed/reports/report.jsonl`） |

# `rush adopt` —— 下游接管（二次开发第一步）

把 rushwind-admin 快照从「上游镜像」模式切换为下游自有仓。

## 背景

rushwind-admin 的 proto 契约与 react 前端是从 go-wind-admin 同步来的镜像，由 sha256
清单 + CI 门禁保护（语义是「防手改」）。这套机制对维护者是对的，对下游二次开发是反的：
新增自己的 proto、修改自己的前端页面必然红 CI，而重建清单的 sync 模式又要求持有上游仓
（Windows 侧 `D:\GoProject\go-wind-admin`）。

`rush adopt` 做四件事：

1. 以**当前树**为基线重建 `backend/api/MANIFEST.sha256` 与
   `frontend/admin/react.MANIFEST.sha256`；
2. 从 `.github/workflows/ci.yml` 剥离两个同步门禁步（连同紧邻的注释块）；
3. 上游漂移基线 `react.UPSTREAM.sha256` 默认保留并提示，`--prune-upstream-baseline` 删除；
4. 两个 sync 脚本**机制性退役**：改写为拒跑 stub（sync 会整树覆盖、`--check` 会把手改当
   篡改，对下游都是反向语义），`--keep-sync-scripts` 保留原脚本。

幂等可重入。

## 用法

```shell
rush adopt --dry-run   # 预览
rush adopt             # 接管
```

## 参数

| 参数 | 说明 |
|:---|:---|
| `--repo <dir>` | rushwind-admin 仓库根目录（缺省 `.`） |
| `--dry-run` | 只报告将要发生的变更，不写任何文件 |
| `--keep-gates` | 保留 CI 门禁步，只重建清单（仍想跟踪上游的维护者模式） |
| `--skip-proto` / `--skip-react` | 跳过对应同步面 |
| `--prune-upstream-baseline` | 删除上游漂移基线 `react.UPSTREAM.sha256` |
| `--keep-sync-scripts` | 保留 sync-*.sh 原脚本（默认退役为拒跑 stub） |

# `rush manifest` —— 同步面清单维护

校验或重建 proto 与 react 两个同步面的 sha256 清单（缺省校验，只读）。

## 用法

```shell
rush manifest proto --rebuild   # backend/api/protos 面
rush manifest react --rebuild   # frontend/admin/react 面
rush manifest proto             # 默认只校验（只读）
rush manifest proto --watch     # 持续监控漂移
```

## 校验 / 重建 / watch

- **校验（缺省）**：按内容映射比较，对行序不敏感；对未接管的仓库做只读校验同样准确。
- **重建 `--rebuild`**：以当前树为基线重写清单。接管后新增/修改了 proto 或前端文件，
  重建基线让 CI 保持绿灯。
- **watch `--watch`**：持续监控，漂移出现/消失/变化时即时报（状态迁移才报，ndjson 可选；
  Ctrl-C 停止），`--interval-secs <n>` 轮询间隔（缺省 2 秒）。

## 清单算法

与被替换的 shell 脚本逐字对齐：

- proto 面哈希前剥 UTF-8 BOM；
- react 面排除 `node_modules` / `dist` 目录与 git 忽略路径（`git check-ignore` 同款语义），
  字节级哈希；
- 要求在 git 工作树内执行。

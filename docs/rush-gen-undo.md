# `rush gen undo` —— 回滚一个实体的全部生成物

按 `.rush/<name>.json` 规格文件反向移除一个实体的全部生成物，与
[`gen entity`](./rush-gen-entity.md) / [`gen pages`](./rush-gen-pages.md) 成对：

- 后端链：proto 双面、SeaORM 实体、repo、service、五处注册、独立建表迁移；
- 前端：三栈页面组与菜单 / 路由登记；
- 规格文件本身。

**数据库表不动**（已有数据自留；要删表请手动处理）。幂等。

## 用法

```shell
rush gen undo widget --dry-run   # 预览
rush gen undo widget             # 回滚
```

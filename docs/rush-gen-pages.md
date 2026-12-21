# `rush gen pages` —— 前端 CRUD 页面组生成（React / Vben / Element 三栈）

为 [`rush gen entity`](./rush-gen-entity.md) 生成的实体配套生成前端页面组；`--stack`
选择目标栈（缺省 react）。

## 用法

```shell
# 字段从 .rush/widget.json 规格文件继承（gen entity 已落盘）
rush gen pages widget

# 三栈切换：react（缺省）/ vben / element
rush gen pages widget --stack vben
rush gen pages widget --stack element

# 或显式给出字段（与 gen entity 相同的语法；显式值优先于规格）
rush gen pages widget \
  --field code:string --field label:string \
  --field "state:enum(0=OFF,1=ON@default=ON)" --code-field code
```

## 三栈生成形状

- **react**：hooks + ProTable 列表 + DrawerForm 抽屉 + 双语 locale + seed.rs 菜单种子
  （`seed_gen_menu_<name>`，按 path 幂等）；
- **vben**：自包含 composables（vue-query + requestApi 直连）+ vxe-grid 列表（index.vue）+
  useVbenForm 抽屉 + 前端静态路由模块（`router/routes/modules/app/<group>.ts`，
  菜单 = 路由条目）；
- **element**：自包含 composables + ProPage 配置式列表 + ProModal/ElForm 抽屉 + 静态路由
  模块。

三个栈的模板都以仓内真实页链为基准（dict / language），生成后在对标的真实仓上过
vue-tsc / tsc 验证。

## 生成物（react 栈，都在 `frontend/admin/react/` 下）

- `src/api/hooks/<entity>.ts` —— **自包含类型 + requestApi 原生调用**：不依赖上游重新
  生成 TS 客户端，与生成客户端走同一条 axios 通道（token 注入、错误拦截照常生效）
- `src/pages/app/<group>/<plural>/` —— ProTable 列表 + DrawerForm 编辑抽屉 + constants +
  index（字段驱动列与表单控件；枚举/布尔渲染 Tag）
- `src/locales/zh-CN|en-US/_modules/<entity>.json` —— 双语文案骨架

vben / element 栈的页面与路由模块落在各自前端仓的对应目录，菜单 = 前端静态路由条目。

## 路由与菜单

路由注册是后端菜单种子驱动的（react 栈）：页面文件放到位即被动态路由拾取；菜单种子由本
命令一并写入 `seed.rs`（`seed_gen_menu_<name>`，按 path 幂等增量，父目录缺失时自动补
CATALOG 行——存量库也生效）。

字段清单缺省读规格文件 `.rush/<name>.json`（gen entity 落盘），显式 `--field` 优先；
`--group` 会写回规格文件。

## 参数

| 参数 | 说明 |
|:---|:---|
| `--stack <react|vben|element>` | 目标前端栈（缺省 react） |
| `--group <DIR>` | 页面分组目录（`pages/app/<group>/<plural>`，缺省 `system`） |
| `--route-prefix <PREFIX>` | 路由前缀（须与 gen entity 一致，缺省 `/admin/v1/<复数>`） |
| `--field` / `--code-field` / `--global` | 与 gen entity 同语法；缺省继承规格文件，显式值优先 |
| `--regen` | 既有页面组覆盖 |
| `--dry-run` | 预览 |

生成后建议 `pnpm typecheck`（已在真实 rushwind-admin 前端上验证通过）。回滚见
[`gen undo`](./rush-gen-undo.md)。

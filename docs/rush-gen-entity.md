# `rush gen entity` —— 领域实体后端全链生成

为一个标准 CRUD 实体生成 rushwind-admin 的整条后端链（模板基准：仓内最小的 dict_type
实体链），一次命令拿到可编译的骨架。

## 用法

```shell
# 标准 CRUD 实体
rush gen entity widget \
  --field code:string --field quantity:u32 --field is_active:bool

# 带唯一编码（Get 获得 code 臂与 /widgets/code/{code} 附加路由）
rush gen entity widget --field code:string --code-field code

# 平台全局表（全链去租户）
rush gen entity setting --global --field key:string

# 枚举字段（proto enum → 文本列，仓内标准模式）
rush gen entity task --field state:enum(0=DRAFT,1=ACTIVE@default=ACTIVE)

# 时间字段（线上 RFC3339 字符串；落库分两味——timestamp 无时区、
# timestamptz 带 FixedOffset；页面端三栈日期控件 + 区间搜索）
rush gen entity task --field start_at:timestamp --field end_at:timestamptz

# 生成后自动 cargo check 验证
rush gen entity widget --field code:string --code-field code --check
```

## 字段模型

`string|i32|u32|i64|u64|bool|f64|timestamp|timestamptz|enum(0=A,1=B@default=B)`

- `--code-field <FIELD>`：要求该字段为 string，生成的实体给该列带 `#[sea_orm(unique)]`
  （建表派生生成 UNIQUE 约束，code 臂查询的唯一性落在 schema 上）。
- `--global`：平台全局表，同时裁剪消息、实体、repo（global 臂）与 service 的租户面。
- 枚举按仓内标准模式生成：消息内嵌 enum、SeaORM 文本列、i32↔文本转换函数、`@default`
  为未识别值回退。
- 时间字段按仓内习语生成：proto `google.protobuf.Timestamp`、实体 chrono 列、边界转换走
  `rushwind-storage-seaorm-support` 的 time 助手（两味分别用 naive 与 FixedOffset 对）。
- 标准尾段三列（created_at / updated_at / deleted_at）按 house 现行形态落 **timestamptz**
  （`DateTime<FixedOffset>`——列类型自身携带瞬间与偏移，是程序层写错时的 tz 级冗余防线）；
  `timestamp` 规格仅供存量 naive 列的内省与显式需要。

标准列（id / sort_order / 审计人与时间戳；租户表含 tenant_id）自动带上。

## 生成物

- 消息面 proto：`backend/api/protos/widget/service/v1/widget.proto`
- admin HTTP 注解面 proto：`backend/api/protos/admin/service/v1/i_widget.proto`
  （List / Get / Create / Update / Delete 五条路由，前缀缺省 `/admin/v1/widgets`）
- SeaORM 实体：`backend/services/admin-api/src/data/sys_widgets.rs`
- repo（`repo_shell!` 宏 + 租户作用域批量删除）：
  `backend/services/admin-api/src/data/repos/widget.rs`
- service 实现（对齐 rushwind-gen-http 生成的 Handlers trait）：
  `backend/services/admin-api/src/services/widget.rs`
- 五处注册（行级手术插入，幂等）：`data.rs` / `migration.rs` / `data/repos/mod.rs` /
  `services.rs` / `server/rest.rs`（use 导入块 + mount 表）
- 独立建表迁移：`migration.rs` 的 migrations vec 尾部追加一个独立 `EntityTables` 迁移
  （迁移名带日期戳，house 惯例——新表面不进 init 链）；全新库随 init 依序建表，已有库
  （init 不重放）下次启动由 migrator 追踪应用，[`gen undo`](./rush-gen-undo.md) 成对摘除
- proto MANIFEST 自动重建（`--skip-manifest` 跳过）
- 实体规格文件 `.rush/<name>.json`：字段清单的唯一真相，[`gen pages`](./rush-gen-pages.md)
  免重输 `--field` 的默认输入（应提交进仓）

## 参数

| 参数 | 说明 |
|:---|:---|
| `--table <NAME>` | 表名（缺省 `sys_<复数>`） |
| `--package <PKG>` | 消息面 package（缺省 `<name>.service.v1`） |
| `--route-prefix <PREFIX>` | 路由前缀（缺省 `/admin/v1/<复数>`） |
| `--code-field <FIELD>` | 唯一编码字段（须为 string）：启用 Get 的 code 臂与 `/code/{code}` 附加路由 |
| `--global` | 平台全局表：全链去租户 |
| `--auth-free` | 把本服务全部方法登记进免鉴权白名单（auth_free.rs） |
| `--regen` | 既有生成物按规格覆盖（`--field` 缺省时整体读 `.rush/<name>.json`） |
| `--check` | 生成后执行 `cargo check -p admin-api` 验证 |
| `--skip-manifest` | 跳过 proto MANIFEST 重建 |
| `--dry-run` | 预览全部动作不落盘 |

## 生成之后

`cargo check` 即绿（在真实 rushwind-admin 上以三个实体验证过：code 臂、全局+枚举、三者
组合，零警告），建议顺手 `cargo fmt`。已部署库的说明与 seed / testbed 等后续手动步骤见
命令输出的提示。

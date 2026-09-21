[Wiki 首页](Home) | [English](WIKI_EN) | **简体中文**
# MeowEco Economy 中文使用指南

文档版本：`26.10.0`

MeowEco 是一个运行在 Paper 服务端的多货币经济插件，提供玩家余额、转账、兑换、转账税、冻结资金、富人税、排行榜、Vault 与 PlaceholderAPI 集成、事务级数据迁移和持久化交易审计。

本指南面向服主、管理员和插件开发者。命令中的 `coins`、`points`、`gems` 都是示例，请替换为你在 `config.yml` 中配置的货币 ID。

## 目录

- [环境要求与兼容性](#环境要求与兼容性)
- [安装与首次启动](#安装与首次启动)
- [切换语言](#切换语言)
- [文件与目录](#文件与目录)
- [完整配置说明](#完整配置说明)
- [命令](#命令)
- [权限](#权限)
- [从其他经济插件迁移](#从其他经济插件迁移)
- [交易审计](#交易审计)
- [货币政策报告](#货币政策报告)
- [Vault 集成](#vault-集成)
- [PlaceholderAPI](#placeholderapi)
- [TrMenu 与商店集成](#trmenu-与商店集成)
- [开发者 API](#开发者-api)
- [备份与升级](#备份与升级)
- [故障排查](#故障排查)

## 环境要求与兼容性

| 组件 | 要求 |
| --- | --- |
| 服务端 | Paper `26.1.x` 或 `26.2`；基于相同 Paper 版本的 Purpur 等分支预计兼容 |
| Java | Java `25` |
| 客户端安装 | 不需要 |
| 默认存储 | SQLite |
| 可选存储 | 兼容 MySQL 8 的数据库服务器 |
| 可选集成 | Vault、PlaceholderAPI、TrMenu 等菜单插件 |

MeowEco 是 Paper 插件。当前构建不声明为可直接运行在 Spigot、Bukkit、Fabric、Forge 或 Velocity 上的版本。

## 安装与首次启动

1. 停止服务器。
2. 从 [Modrinth](https://modrinth.com/plugin/meoweco) 或 [GitHub Releases](https://github.com/xiaoyiluck666/MeowEco/releases) 下载最新 JAR。
3. 将 JAR 放入服务器的 `plugins/` 目录。
4. 如需兼容其他经济插件或显示变量，可在首次启动前安装 Vault 和 PlaceholderAPI。
5. 启动服务器并等待 MeowEco 加载完成。
6. 确认已经生成 `plugins/MeowEco/config.yml` 和 `plugins/MeowEco/lang/`。
7. 玩家进入服务器一次，然后执行：

```text
/meco bal
/meco debug currencies
```

正常启动日志应包含：

```text
MeowEco API registered.
MeowEco enabled!
```

如果启动时已经安装 Vault 或 PlaceholderAPI，日志还会显示相应的注册信息。后续新增这些可选插件时需要重启服务器。

### 五分钟初始化清单

1. 在 `storage.type` 选择 `sqlite` 或 `mysql`。
2. 在 `currencies` 下定义需要的货币。
3. 将 `default-currency` 设置为一个真实存在的货币 ID。
4. 检查汇率、转账税和富人税规则。
5. 普通配置修改后执行 `/meco reload`。
6. 如果修改了存储、统计或启动时集成，请完整重启服务器。

## 切换语言

默认语言是英文：

```yaml
messages:
  language: "en_US"
```

中文服修改为：

```yaml
messages:
  language: "zh_CN"
```

保存 `config.yml` 后执行：

```text
/meco reload
```

语言文件位于 `plugins/MeowEco/lang/en_US.yml` 和 `plugins/MeowEco/lang/zh_CN.yml`。两份文件都可以自行修改。升级时会补全缺失的语言键，不会主动覆盖已经自定义的内容。

无法识别的语言值会回退到英文。

## 文件与目录

| 路径 | 用途 |
| --- | --- |
| `plugins/MeowEco/config.yml` | 主配置文件 |
| `plugins/MeowEco/lang/en_US.yml` | 英文消息 |
| `plugins/MeowEco/lang/zh_CN.yml` | 简体中文消息 |
| `plugins/MeowEco/database.db` | 使用 SQLite 时的数据库 |
| `plugins/MeowEco/migration-input/` | CSV 迁移器允许读取的文件目录 |
| `plugins/MeowEco/migration-backups/` | 正式迁移前自动生成的 CSV 快照 |
| `plugins/MeowEco/audit-exports/` | 审计 CSV 导出目录 |

账户数据表名是 `meoweco_accounts`，审计数据表名是 `meoweco_audit_log`。两张表位于同一个 SQLite 或 MySQL 数据库中。

## 完整配置说明

主配置文件是 `plugins/MeowEco/config.yml`。YAML 缩进只能使用空格，不要使用 Tab。

### Reload 与重启的区别

| 修改内容 | `/meco reload` | 完整重启 |
| --- | --- | --- |
| 语言和消息文件 | 支持 | 不需要 |
| 货币信息和默认货币 | 支持 | 不需要 |
| 汇率 | 支持 | 不需要 |
| 富人税规则和计划 | 支持 | 不需要 |
| 存储类型或数据库连接 | 不支持 | 必须 |
| 新安装 Vault 或 PlaceholderAPI | 不支持 | 必须 |
| bStats 初始化 | 不支持 | 必须 |
| 更新检查任务开关或周期 | 建议重启 | 必须 |

修改 `storage.type` 不会自动搬运数据，`/meco reload` 也不会切换已经打开的数据库连接。SQLite 与 MySQL 之间需要单独设计数据迁移流程。

### 语言、统计与更新检查

```yaml
messages:
  language: "zh_CN"

metrics:
  enabled: true
  bstats-plugin-id: 0

update-checker:
  enabled: true
  interval: 24
  slug: "meoweco"
```

- `messages.language` 支持 `en_US` 和 `zh_CN`。
- `metrics.enabled: false` 会关闭 MeowEco 的 bStats 初始化。
- 只有 `enabled` 为 true 且 `bstats-plugin-id` 是已注册的正数 ID 时才会启动统计。
- 官方 `26.10.0` 默认 ID 为 `0`，因此保持默认值时不会发送统计。
- `update-checker.interval` 的单位是小时；无效或小于等于零的值会回退为 24 小时。

### SQLite

SQLite 不需要额外数据库服务，是最简单的选择：

```yaml
storage:
  type: sqlite
```

数据库会创建在 `plugins/MeowEco/database.db`。SQLite 适合单台 Paper 服务器，MeowEco 会启用 WAL 模式并使用单个数据库连接。

### MySQL

先创建数据库和专用用户：

```sql
CREATE DATABASE meoweco CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'meoweco'@'%' IDENTIFIED BY '请替换为强密码';
GRANT ALL PRIVILEGES ON meoweco.* TO 'meoweco'@'%';
FLUSH PRIVILEGES;
```

然后配置 MeowEco：

```yaml
storage:
  type: mysql
  mysql:
    host: 127.0.0.1
    port: 3306
    database: meoweco
    username: meoweco
    password: "请替换为强密码"
    use-ssl: false
    connect-timeout: 10000
    socket-timeout: 30000
    pool:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 10000
      validation-timeout: 5000
      idle-timeout: 600000
      max-lifetime: 1800000
    properties: {}
```

修改存储配置后必须重启。远程 MySQL 需要允许 Paper 服务器通过防火墙访问；在不可信网络中应启用 SSL。发布 JAR 已内置 MySQL 驱动。

### 定义货币

```yaml
default-currency: "coins"

currencies:
  coins:
    display-name: "&e金币"
    singular: "金币"
    plural: "金币"
    initial-balance: 100.0
    decimal-places: 2
    transfer-tax: 0.0
  points:
    display-name: "&b点券"
    singular: "点券"
    plural: "点券"
    initial-balance: 0.0
    decimal-places: 0
    transfer-tax: 0.05
```

| 配置项 | 含义 |
| --- | --- |
| 货币配置段名称 | 命令、变量、SQL 和集成使用的稳定 ID；运行时统一转成小写 |
| `display-name` | 消息中显示的名称，支持传统 `&` 颜色代码 |
| `singular` | 单数名称，供集成和格式化变量使用 |
| `plural` | 复数名称，供 Vault 和变量使用 |
| `initial-balance` | 首次为玩家创建该货币账户时写入的余额 |
| `decimal-places` | 输入与存储允许的小数位；支持非负数，日常建议使用 0-2 |
| `transfer-tax` | `/pay` 的转账税比例，运行时限制在 `0.0-1.0` |

重要行为：

- 玩家每次进入服务器时，插件会为所有缺失的已配置货币创建账户。
- 修改 `initial-balance` 不会追溯修改老账户，只影响后续新建账户。
- 从配置中删除货币不会删除 SQL 中的历史数据，但普通命令将无法解析该货币 ID。
- 命令省略货币时使用默认货币，Vault 也只暴露默认货币。
- `default-currency` 不存在时，插件会选择第一个已加载货币并在日志中警告。
- 命令输入的小数位超过货币配置时会被拒绝。

### 转账税

当 `transfer-tax: 0.05` 时，玩家支付 `100 coins` 会从付款人扣除 100，收款人收到 95，剩余 5 从流通中移除。也可以为每种货币配置 `transfer-tax-tiers`，使用与富人税相同的边际分级税率：

```yaml
transfer-tax: 0.0
transfer-tax-tiers:
  - threshold: 0.0
    rate: 0.0
  - threshold: 10000.0
    rate: 0.01
  - threshold: 100000.0
    rate: 0.03
```

审计中付款方记录完整支出，收款方记录实际入账金额。

转账税只应用于玩家支付，不会自动应用于管理员改余额或货币兑换。

### 汇率

汇率含义是 `1 个源货币 = N 个目标货币`：

```yaml
exchange-rates:
  enabled: true
  coins:
    points: 0.1
    gems: 0.01
  points:
    coins: 10.0
```

玩家兑换命令：

```text
/meco exchange 100 coins points
```

MeowEco 按以下顺序查找汇率：

1. 直接的 `源货币 -> 目标货币` 汇率。
2. 通过默认货币中转，两段都可以使用直接或反向汇率。
3. 找不到有效路径时拒绝兑换。

运行时设置并保存直接汇率：

```text
/meco setrate coins points 0.1
```

兑换结果会按照目标货币精度进行四舍五入。两种货币的变化位于同一个数据库事务中，并共享同一个审计交易 ID。

### 富人税

```yaml
rich-tax:
  enabled: true
  currencies:
    coins:
      enabled: true
      tiers:
        - threshold: 100000.0
          rate: 0.02
        - threshold: 250000.0
          rate: 0.05
        - threshold: 1000000.0
          rate: 0.10
    gems:
      enabled: true
      threshold: 5000.0
      rate: 0.02
  start-time: "03:00"
  interval: "24h"
  destination:
    type: "system"
    player: "Admin"
```

- 只有列在 `rich-tax.currencies` 下的货币会参与计算。
- `tiers` 按门槛升序排列，使用边际税率：每档税率只作用于本档区间。
- 例如余额 1,200,000 会分别按 100,000 / 2%、250,000 / 5%、1,000,000 / 10% 三个区间计算，不会将全部余额直接乘以 10%。
- 旧版 `threshold` + `rate` 配置仍兼容；存在 `tiers` 时优先使用分级税率。
- `start-time` 使用服务器本地时区，格式为 `HH:mm`。
- `interval` 支持 `30m`、`6h`、`1d` 等秒/分钟/小时/天写法；纯数字按分钟处理。
- `destination.type: system` 表示税款从流通中移除。
- `destination.type: player` 表示税款转入指定玩家账户。
- 排行榜隐藏账户和保留用户名 `tax` 不会进入富人税候选查询。

## 货币政策报告

使用只读报告查看每种已配置货币的状态，再决定是否调整政策：

```text
/meco policy report
```

报告会异步执行数据库查询，并显示总发行量、流通余额（总余额减去冻结资金）、可见账户数，以及首富账户（`top1`）和前十账户（`top10`）占总量的比例。同时会输出当前富人税的去向、各货币门槛和税率。

报告跟随 `messages.language`：`en_US` 使用 `plugins/MeowEco/lang/en_US.yml`，`zh_CN` 使用 `plugins/MeowEco/lang/zh_CN.yml`。可以像修改其他插件消息一样，自定义 `policy-report-*`、`policy-status-*` 和 `policy-destination-*` 这些键的翻译、颜色和措辞。编辑后执行 `/meco reload`。

建议把它作为固定运维循环：先记录基线，再调整富人税或其他货币“水龙头/蓄水池”，之后对比下一次报告和 `/meco audit export` 导出的记录。报告只用于观测，不会修改余额或配置；集中度是政策复盘信号，不代表价格一定保持不变。

示例：玩家有 150,000 金币，门槛为 100,000，税率为 5%。应税部分是 50,000，最终扣税 2,500 金币。

使用玩家作为税款接收人时，应先确认启动日志能够正确解析该玩家。

### 精度安全报告

```yaml
precision-migration:
  report-on-startup: true
```

启动检查会报告数据库中小数位超过当前货币配置的余额，不会修改任何资金。

手动执行：

```text
/meco precision report
```

例如把货币精度从两位小数改成整数前，应先查看此报告。

## 命令

命令写法说明：

- `<值>` 表示必填。
- `[值]` 表示可选。
- 省略货币时使用 `default-currency`。
- 玩家名可能从在线玩家、MeowEco 已存账户或服务端离线玩家缓存中解析。

### 玩家命令

| 命令 | 用途 | 权限 |
| --- | --- | --- |
| `/meco` | 显示帮助 | 无 |
| `/meco bal [currency]` | 查询自己的余额 | `meoweco.balance` |
| `/meco bal <player> [currency]` | 查询其他玩家余额 | `meoweco.balance` 和 `meoweco.balance.other` |
| `/meco pay <player> <amount> [currency]` | 向其他玩家付款 | `meoweco.pay` |
| `/meco exchange <amount> <from> <to>` | 兑换货币 | `meoweco.balance`，并且兑换功能已开启 |
| `/meco top [currency]` | 显示前十名和全服总量 | `meoweco.top` |

兼容命令包括 `/money`、`/balance`、`/bal`、`/pay`、`/baltop`、`/moneytop` 和 `/ecotop`。MeowEco 会拦截这些标签并转发到统一处理器。

冻结资金仍属于总余额，但不能用于扣款、支付、兑换，也不会算作富人税查询中的可用资金。

### 管理员命令

| 命令 | 用途 |
| --- | --- |
| `/meco give <player> <amount> [currency]` | 增加资金；目标账户不存在时先以零余额创建 |
| `/meco take <player> <amount> [currency]` | 扣除可用资金 |
| `/meco set <player> <amount> [currency]` | 将总余额设置为非负数 |
| `/meco freeze <player> <amount> [currency]` | 把可用资金划入冻结部分 |
| `/meco unfreeze <player> <amount> [currency]` | 将冻结资金释放为可用资金 |
| `/meco deductfrozen <player> <amount> [currency]` | 同时减少冻结余额和总余额 |
| `/meco setrate <from> <to> <rate>` | 设置直接汇率并保存到 `config.yml` |
| `/meco hide <player>` | 从排行榜和全服总量中排除账户 |
| `/meco unhide <player>` | 重新包含该账户 |
| `/meco refresh` | 清除余额/排行缓存并修复可解析的 `Unknown` 玩家名 |
| `/meco reload` | 重载消息、货币、汇率和富人税任务 |
| `/meco checkupdate` | 立即检查 Modrinth 更新 |
| `/meco debug` | 开关运行时调试日志 |
| `/meco debug currencies` | 输出已加载货币 ID |
| `/meco precision report` | 只报告历史余额精度问题，不修改余额 |
| `/meco migrate ...` | 预览或执行余额迁移 |
| `/meco audit ...` | 查看或导出审计记录 |
| `/meco policy report` | 只读查看发行量、流通量、财富集中度和富人税配置 |

`/eco`（别名 `/economy`）也提供余额、排行、增减、设置、冻结、解冻、扣冻结资金、汇率、隐藏和刷新等管理入口。

`/meco take` 和拦截的 `/take` 使用 `meoweco.take`；`/eco take` 使用 `meoweco.eco.take`。配置权限时建议统一使用一种管理命令入口。

## 权限

| 权限 | 默认 | 用途 |
| --- | --- | --- |
| `meoweco.balance` | 所有人 | 查询自己余额和进入兑换命令 |
| `meoweco.balance.other` | OP | 查询他人余额 |
| `meoweco.pay` | 所有人 | 玩家支付 |
| `meoweco.top` | 所有人 | 排行榜和全服总量 |
| `meoweco.take` | OP | `/meco take` 与 `/take` |
| `meoweco.reload` | OP | `/meco reload` |
| `meoweco.eco.give` | OP | 增加资金 |
| `meoweco.eco.take` | OP | `/eco take` |
| `meoweco.eco.set` | OP | 设置余额 |
| `meoweco.eco.freeze` | OP | 冻结资金 |
| `meoweco.eco.unfreeze` | OP | 解冻资金 |
| `meoweco.eco.deductfrozen` | OP | 扣除冻结资金 |
| `meoweco.debug` | OP | 调试命令 |
| `meoweco.admin` | OP | 迁移、审计、精度、汇率、隐藏、刷新、更新检查以及声明的管理员子权限 |

`meoweco.admin` 包含 `plugin.yml` 中声明的管理员子节点，但在非 OP 权限设计中，它不会自动代替 `meoweco.balance`、`meoweco.pay`、`meoweco.top` 等普通玩家节点。

## 从其他经济插件迁移

迁移会把来源余额写入一个已经配置好的 MeowEco 货币。它执行的是**设置余额**，不是把来源金额累加到当前目标余额。

支持的来源：

- 任意已经注册到 Vault 的在线经济 Provider
- EssentialsX `userdata/*.yml`
- UTF-8 CSV

所有迁移命令都需要 `meoweco.admin`。除非加入 `--apply`，否则命令只做 dry-run 预览。

### 生产迁移清单

1. 配置目标 MeowEco 货币及其小数精度。
2. 在最终迁移窗口暂停商城、奖励和其他经济写入。
3. 做完整数据库备份：SQLite 应停服后复制整个 MeowEco 目录，MySQL 应执行数据库 dump。
4. 启动服务器，并保证 MeowEco 和来源经济插件同时可用。
5. 执行 dry-run，记录账户数量、总额、跳过行和警告。
6. 在正式执行前处理不符合预期的跳过记录。
7. 对同一个命令只添加一次 `--apply`。
8. 使用 `/meco bal`、`/meco top` 和 `/meco audit` 抽查玩家。
9. 验证通过后停用旧经济 Provider，重启并通过 Vault 测试商城等依赖插件。

### Vault 迁移

列出可用来源：

```text
/meco migrate sources
```

预览指定 Provider：

```text
/meco migrate vault coins Essentials
```

正式执行：

```text
/meco migrate vault coins Essentials --apply
```

当只存在一个非 MeowEco 的 Vault 经济 Provider 时，可以省略名称。来源插件必须保持启用直到迁移结束。迁移器会遍历服务端已知的离线玩家，并向选中的 Vault Provider 查询余额。

只要 EssentialsX、CMI、XConomy、The New Economy 等插件通过标准 Vault API 提供余额，就可以使用此方式迁移。

### EssentialsX 用户数据迁移

默认目录：

```text
plugins/Essentials/userdata/
```

预览与执行：

```text
/meco migrate essentials coins
/meco migrate essentials coins --apply
```

也可以用一个命令参数指定目录：

```text
/meco migrate essentials coins plugins/Essentials/userdata
```

每个文件名必须是以 `.yml` 结尾的 UUID。MeowEco 读取 `money` 字段，并在存在时使用 `last-account-name`。

### CSV 迁移

把文件放入：

```text
plugins/MeowEco/migration-input/
```

必填列：

- `uuid`
- 一个名为 `balance`、`money`、`points` 或 `amount` 的余额列

可选玩家名列可以叫 `username`、`name` 或 `player`。

示例：

```csv
uuid,username,balance
d290f1ee-6c54-4b01-90e6-d701748f0851,Alice,1250.50
2c1e4b10-a31f-43c2-8ff7-2beed389533c,Bob,90
```

执行：

```text
/meco migrate csv coins balances.csv
/meco migrate csv coins balances.csv --apply
```

支持带引号的 CSV 字段和 UTF-8 BOM。负数、非有限数、格式错误或 UUID 无效的行会被跳过，并显示在预览警告中。同一个 UUID 出现多次时，以最后解析到的行作为结果。

### 事务、精度与备份

- 预览中有效的余额会先按目标货币精度四舍五入。
- 已有账户会更新余额和用户名，原冻结余额保持不变。
- 新账户的冻结余额为零。
- 解析后的整批数据在一个数据库事务中提交。
- 数据库执行失败时，整批余额和审计写入都会回滚。
- 每个导入账户生成一条 `MIGRATE_SET` 审计记录，整批共享一个交易 ID。
- 正式执行前会生成 `migration-backups/before-<currency>-<timestamp>.csv`。

自动 CSV 只包含此次迁移触及的**已有目标账户**的旧余额。新创建账户不会出现在 CSV 中，因此同时包含新建和更新账户时，这个文件本身不是完整回滚。验证完成前必须保留完整 SQLite/MySQL 备份。

## 交易审计

MeowEco 将成功的资金变化和调用上下文写入 `meoweco_audit_log`。失败操作不会产生审计记录，审计写入与余额变化处于同一个 SQL 事务中。

### 查看玩家记录

```text
/meco audit <player> [currency] [limit]
```

示例：

```text
/meco audit Alice
/meco audit Alice coins 25
/meco audit Alice all 50
```

命令默认显示 10 条，最多 50 条。需要指定条数但不限制货币时，第二个参数使用 `all`。

### 导出近期记录

```text
/meco audit export [limit]
```

默认和最大导出数量都是 10,000 条。文件写入 `plugins/MeowEco/audit-exports/audit-<timestamp>.csv`，顺序为最新记录优先。

### 审计字段

| 字段 | 含义 |
| --- | --- |
| `transaction_id` | 关联 ID；同一次转账或兑换的双方记录共享此 ID |
| `created_at` | 事件时间 |
| `uuid`、`username` | 受影响账户 |
| `currency` | 货币 ID |
| `operation` | 变化类型 |
| `amount` | 带方向或上下文的变化金额；最终状态应以前后值为准 |
| `balance_before`、`balance_after` | 总余额变化 |
| `frozen_before`、`frozen_after` | 冻结余额变化 |
| `source` | 玩家进入、命令、Vault、API、富人税或迁移等调用入口 |
| `actor` | 玩家、控制台、定时任务或外部插件上下文 |

操作类型包括 `CREATE_ACCOUNT`、`DEPOSIT`、`WITHDRAW`、`TRANSFER_OUT`、`TRANSFER_IN`、`EXCHANGE_OUT`、`EXCHANGE_IN`、`FREEZE`、`UNFREEZE`、`DEDUCT_FROZEN` 和 `MIGRATE_SET`。

当前没有自动清理审计数据的保留周期配置。运维时应监控审计表大小，并按照服务器的数据保留规则定期归档导出文件。

## Vault 集成

Vault 必须在服务器启动前安装。MeowEco 会以最高优先级注册 Economy Provider。

Vault 只暴露 `default-currency`。修改默认货币并执行 `/meco reload` 后，Vault 调用会使用新的默认货币，但其他插件可能缓存 Provider 或货币信息，因此生产环境切换后应重启。

Vault 行为：

- 支持玩家账户。
- 带世界参数的方法仍使用同一份全局玩家余额。
- 不实现 Vault Bank。
- Vault 存取款会以来源 `vault` 写入审计。
- Vault 无法暴露其他 MeowEco 货币；其他货币应使用命令、PlaceholderAPI 或 MeowEco API。

## PlaceholderAPI

PlaceholderAPI 必须在启动前安装。变量标识符是 `meoweco`。

### 货币信息

| 变量 | 结果 |
| --- | --- |
| `%meoweco_currency_id%` | 默认货币 ID |
| `%meoweco_currency_display%` | 默认货币显示名 |
| `%meoweco_currency_singular%` | 默认货币单数名 |
| `%meoweco_currency_plural%` | 默认货币复数名 |
| `%meoweco_currency_id_points%` | 指定货币 ID |
| `%meoweco_currency_display_points%` | 指定货币显示名 |
| `%meoweco_currency_singular_points%` | 指定货币单数名 |
| `%meoweco_currency_plural_points%` | 指定货币复数名 |

### 玩家余额

把 `balance` 替换成 `frozen` 或 `available` 可以读取冻结或可用余额。

| 格式 | 示例 | 输出形式 |
| --- | --- | --- |
| `%meoweco_balance%` | 默认货币 | 带千分位数字 |
| `%meoweco_balance_<currency>%` | `%meoweco_balance_points%` | 带千分位数字 |
| `%meoweco_balance_raw_<currency>%` | `%meoweco_balance_raw_points%` | Java 原始 double |
| `%meoweco_balance_formatted_<currency>%` | `%meoweco_balance_formatted_points%` | 千分位数字加配置的单数货币名 |
| `%meoweco_balance_fixed_<currency>%` | `%meoweco_balance_fixed_points%` | 固定小数位且无千分位 |
| `%meoweco_balance_short_<currency>%` | `%meoweco_balance_short_points%` | `K/M/B/T` 紧凑格式 |

格式也可以省略明确货币，例如 `%meoweco_available_short%` 会使用默认货币。

### 全服总量

必须明确指定货币：

```text
%meoweco_server_total_coins%
%meoweco_server_total_raw_coins%
%meoweco_server_total_formatted_coins%
%meoweco_server_total_fixed_coins%
%meoweco_server_total_short_coins%
```

### 排行榜

```text
%meoweco_top_1_name_coins%
%meoweco_top_1_balance_coins%
%meoweco_top_1_raw_coins%
%meoweco_top_1_formatted_coins%
%meoweco_top_1_fixed_coins%
%meoweco_top_1_short_coins%
```

排名从 1 开始。排名超出范围或货币不存在时返回空字符串。

### 变量缓存行为

- 玩家余额缓存：1 秒
- 排行榜和全服总量缓存：30 秒
- 启动或缓存失效后的第一次请求会异步刷新，可能暂时返回零或空结果。
- MeowEco 自身的成功资金变化会清理相关缓存；数据库外部维护后可以执行 `/meco refresh` 手动清理。

## TrMenu 与商店集成

MeowEco 不内置 TrMenu Action 扩展。兼容性最好的集成方式是使用控制台命令和 PlaceholderAPI。

典型购买流程：

1. 用 `%meoweco_available_points%` 判断可用余额是否达到价格。
2. 让控制台执行 `meco take <玩家> <金额> points` 或 `eco take ...`。
3. 菜单确认扣款成功后再发放物品、权限或奖励。

示意配置：

```yaml
actions:
  left:
    condition: 'js: Number("%meoweco_available_points%") >= 99'
    actions:
      - 'console: meco take %player_name% 99 points'
      - 'console: lp user %player_name% permission set vip.level1 true'
      - 'tell: &a购买成功'
    deny:
      - 'tell: &c点券不足'
```

不同 TrMenu 版本的条件和动作语法可能不同，请按已安装版本调整。控制台需要对应 MeowEco 权限，并应先在测试服完整测试。菜单中的多条命令不是一个数据库事务：如果扣款后奖励命令失败，应通过审计定位并人工补偿。

押金或锁定资金玩法可以使用：

```text
meco freeze <player> <amount> <currency>
meco unfreeze <player> <amount> <currency>
meco deductfrozen <player> <amount> <currency>
```

## 开发者 API

在插件元数据中声明 MeowEco：

```yaml
softdepend: [MeowEco]
```

如果缺少 MeowEco 时插件不能运行，应使用 `depend: [MeowEco]`。

获取服务：

```java
MeowEcoAPI api = MeowEcoAPI.get();
if (api == null) {
    getLogger().warning("MeowEco API is not available");
    return;
}
```

当前方法：

```java
Collection<Currency> getRegisteredCurrencies();
Currency getCurrency(String id);
double getBalance(UUID uuid, String currencyId);
boolean deposit(UUID uuid, String currencyId, double amount);
boolean withdraw(UUID uuid, String currencyId, double amount);
double getFrozenBalance(UUID uuid, String currencyId);
double getAvailableBalance(UUID uuid, String currencyId);
boolean freeze(UUID uuid, String currencyId, double amount);
boolean unfreeze(UUID uuid, String currencyId, double amount);
boolean deductFrozen(UUID uuid, String currencyId, double amount);
```

API 修改金额必须是有限正数，并符合货币小数精度。成功的 API 写入会以来源 `meoweco_api` 记录审计，并清除 Vault 缓存。

这些方法会同步执行数据库操作。不要在 Paper 主线程中重复调用或直接执行远程 MySQL 操作；数据库密集任务应放到异步任务中，使用线程敏感的 Bukkit API 前再切回主线程。

## 备份与升级

### SQLite 备份

1. 正常停止服务器。
2. 复制整个 `plugins/MeowEco/` 目录，包括 `database.db` 和可能存在的 SQLite 辅助文件。
3. 将副本保存在运行目录之外。

### MySQL 备份

```bash
mysqldump --single-transaction -u meoweco -p meoweco > meoweco-backup.sql
```

### 升级流程

1. 阅读新版 Release Notes。
2. 停止服务器，备份数据库和 MeowEco 配置。
3. 替换 JAR，不要删除 `plugins/MeowEco/`。
4. 启动服务器并检查数据库结构和配置更新日志。
5. 执行 `/meco debug currencies`、`/meco precision report` 并抽查余额。
6. 重新开放购买前，测试 Vault 商店和 PlaceholderAPI 显示。

MeowEco 会补全缺失的配置和语言键，不会主动覆盖已经自定义的值。每次升级后都应对照新版默认配置。

## 故障排查

### MeowEco 无法加载

- 确认服务端是 Paper 26.1.x/26.2，并运行 Java 25。
- 确认下载的是 Paper JAR，而不是未解压的 ZIP。
- 查看 `logs/latest.log` 中第一条与 MeowEco 相关的异常，不要只看最后的禁用提示。

### 提示货币无效或未加载

- 执行 `/meco debug currencies`。
- 确认货币 ID 直接位于 `currencies` 下。
- 确认 `default-currency` 对应真实存在的 ID。
- 检查 YAML 缩进后执行 `/meco reload`。

### 玩家没有账户

- 让玩家进入服务器一次，插件会为所有配置货币创建账户。
- 管理员 give/set 命令可以创建缺失的目标账户。
- 操作离线玩家时，确认数据库中保存的用户名和 UUID。
- 执行 `/meco refresh` 修复可以解析的 `Unknown` 玩家名。

### 支付或扣款失败

- 分别检查总余额、冻结余额和可用余额。
- 确认金额是正数，并且没有超过货币允许的小数位。
- 使用 `/pay` 时，确认收款人已经拥有该货币账户。
- 查看 `/meco audit <player> all 20`；失败操作本来就不会生成审计记录。

### Vault 商店使用了错误货币

- 把 `default-currency` 设置为正确 ID。
- 执行 `/meco reload` 后再重启，让其他插件重新建立 Provider 状态。
- Vault 只能暴露一种货币。

### Placeholder 显示 0 或空白

- 确认 PlaceholderAPI 在服务器启动时已经安装。
- 确认变量使用了有效的小写货币 ID。
- 等待第一次异步刷新后再次请求变量。
- 外部维护数据库后执行 `/meco refresh`。

### MySQL 连接失败

- 在 Paper 服务器机器上用相同的主机、端口、数据库、用户名和密码测试连接。
- 检查防火墙和 MySQL 用户的来源主机限制。
- 数据库要求时启用 SSL。
- 先检查网络可达性，再考虑提高连接或读取超时。
- 修改存储配置后必须重启。

### 迁移数量不符合预期

- 账户数、总额和跳过数不合理时不要添加 `--apply`。
- Vault 迁移应确认目标 Provider 出现在 `/meco migrate sources` 中，并确认服务端知道相关离线玩家。
- EssentialsX 迁移应检查 UUID 文件名和 `money` 字段。
- CSV 迁移应检查表头和 UTF-8 编码。
- 抽查玩家和总量通过前保留完整数据库备份。

## 获取支持

提交 [Issue](https://github.com/xiaoyiluck666/MeowEco/issues) 时请包含：

- MeowEco 版本
- Paper 和 Java 版本
- 存储类型
- 已删除密码的相关配置
- 完整命令或集成流程
- `logs/latest.log` 中第一条相关错误

[Wiki 首页](Home) | [English](WIKI_EN) | **简体中文**

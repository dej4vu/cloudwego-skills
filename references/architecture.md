# 架构与目录

单仓多服务、网关与 RPC 的职责边界、每个文件放哪。

## 仓库形状 `[主]`

```text
<repo>/
├── app/
│   ├── apigw/            Hertz，用户端入口
│   ├── admingw/          Hertz，管理端入口
│   ├── queue/            Kafka 消费者（集中消费所有 topic）
│   └── {service}/        Kitex RPC 服务
├── idl/
│   ├── rpc/{svc}/        领域 RPC 契约
│   ├── apigw/            用户端 HTTP 契约（含 api.proto）
│   ├── admingw/          管理端 HTTP 契约
│   └── errno/            错误码
├── rpc_gen/              Kitex 生成物 + cwgo 客户端包装（禁止编辑）
├── mq/                   业务事件契约（消息结构 + topic 基名常量）— 独立 module，生产者与消费者共用
└── templates/cwgo/       cwgo 自定义模板
```

跨服务通用的运行时组件**不在业务仓库里**，而是独立仓库 [`github.com/dej4vu/cwgokit`](https://github.com/dej4vu/cwgokit)（两个 module）：

```text
cwgokit/                   核心库 — 面向 Kitex RPC，禁止引入 Hertz
├── cachex/                GORM + Redis 缓存仓库、计数缓存、单飞
├── clientsuite/           Kitex 客户端套件（etcd 解析、gRPC、超时、tracing）
├── serversuite/           Kitex 服务端套件（注册中心、tracing、日志中间件）
├── cryptox/               AES-GCM 加解密
├── errno/                 通用业务错误码 + Kitex BizStatusError 辅助
├── gormx/                 连接池与 not-found 语义转换
├── iplocator/  ipx/       IP 归属地 / 客户端 IP 解析
├── logx/                  日志接口与结构化 payload 脱敏
├── queue/kq/              Kafka 生产者 / 消费者封装（重试、退避、DLQ）
├── ratelimit/  redislock/ 限流 / 分布式锁
cwgokit/hertz/             网关库 — 仅 apigw / admingw 使用，可依赖核心库
├── pbjson/                protojson 编解码、响应信封、SSE 事件编码
├── responsex/             统一响应信封、protojson 请求绑定、错误分类
└── mw/                    客户端 IP、请求 ID、访问日志、CORS
```

拆成两个 module 是为了让纯 RPC 服务不通过 MVS 继承 Hertz 的传递依赖。

`go.work` 把 `app/*`、`rpc_gen`、`mq` 串成工作区；每个目录是独立 module，`app/{svc}/go.mod` 通过 `replace` 指向本地模块，并 `require github.com/dej4vu/cwgokit vX.Y.Z`（网关额外 require `cwgokit/hertz`）。

单个独立服务不需要这套布局，只需保持下文"服务内目录"的形状。

cwgokit 两个 module 的边界只有一条：核心库服务于 Kitex RPC，不引入 Hertz 依赖；凡是 import 了 `github.com/cloudwego/hertz` 的公共代码放 `cwgokit/hertz`。拿不准时问"这段代码需不需要 `app.RequestContext`"，需要就放 `cwgokit/hertz`。

**什么进 cwgokit，什么不进：** 跨服务、与产品无关的通用能力进；业务仓库自己的 `consts`（服务名注册表）与 `mq`（事件 topic / 消息结构体）属于产品契约，留在业务仓库。业务错误码也留在业务仓库的 IDL 里，cwgokit 的 `errno` 只定义跨服务通用码。

## 服务内目录 `[主]`

```text
app/{service}/
├── main.go                        启动顺序：kitexInit → dal.Init → rpc.InitClient → service.InitDeps
├── handler.go                     🚫 生成
├── biz/
│   ├── service/
│   │   ├── init.go                依赖装配（dependencies / d() / InitDeps / ShutdownDeps）
│   │   └── {method}.go            ✅ 业务编排，只在这里
│   ├── dao/{entity}_dao.go        ✅ 数据访问，一文件一 DAO
│   ├── model/{entity}.go          ✅ GORM 模型，不在代码里定义索引
│   ├── pack/{entity}.go           ✅ model ↔ RPC 类型转换
│   ├── producer/                  ✅ Kafka producer
│   └── dal/                       ✅ 存储客户端初始化
├── infra/rpc/client.go            ✅ 下游 RPC client
└── conf/                          ✅ 配置
```

依赖方向单向：`handler → service → dao → pack`。service 不被 dao 反向引用，pack 不依赖 service。

网关的结构对应：

```text
app/apigw/
├── main.go                        rpc.InitClient → iplocator.Init → server.New(WithBindConfig) → 中间件 → 路由
├── router.go                      customizedRegister：非 IDL 路由（支付回调、ping）
├── conf/conf.go                   ✅ 网关本地配置包（GetConf / GetEnv / LogLevel）
├── biz/handler/{pkg}/             🚫 生成，流式桥接除外
├── biz/router/{pkg}/              🚫 生成；middleware.go 是用户扩展点
├── biz/service/{method}.go        ✅ 认证后的编排 + pack + 调 RPC
├── biz/mw/auth.go                 ✅ 认证中间件（只保留与身份模型绑定的部分）
├── biz/pack/                      ✅ 网关类型 ↔ RPC 类型
├── biz/service/support.go         ✅ clientInfo / requestID 等网关级辅助
├── hertz_gen/                     🚫 生成
└── infra/rpc/client.go            ✅
```

响应信封、protojson 编解码、请求 ID、访问日志、客户端 IP、CORS 都在 `cwgokit/hertz`，网关里不再有 `biz/utils/`。

**网关配置包必须留在各网关本地 `app/{apigw,admingw}/conf/`，不要抽到 `cwgokit/hertz`。** `hz` 生成的代码按 `<module>/conf` 这个固定路径引用配置包，抽走会让 `make gen-gw` 失败。配置加载规则是 `GO_ENV` → `conf/<env>/conf.yaml`，`GO_ENV` 为空时默认 `test`；`os.ExpandEnv` 展开 `${VAR}`，再用 `validator` 校验必填项。网关的 `conf.go` 同时提供 `GetConf()` 与 `LogLevel()`，启动时 `hlog.SetLevel(conf.LogLevel())`。

IP 归属地库（`cwgokit/iplocator`）在网关 `main` 里用配置的 `ip2region.db_path` 初始化；初始化失败只打 WARN，访问日志里的 `ipLocation` 降级为"未知"，不阻塞启动。

## 职责边界 `[主]`

| 角色 | 做 | 不做 |
|---|---|---|
| `apigw` / `admingw` | 解析 token、校验登录态、路由、pack、调 RPC | 直连数据库；持有领域事实；业务规则 |
| 领域 RPC 服务 | 拥有表、实现领域规则、调下游 RPC | 接收或重复校验用户 token |
| `queue` | 反序列化、调领域 RPC、重试与 DLQ | 业务逻辑；长耗时执行（交给专用 worker） |

每张表只有一个 owner service。整个项目每个环境**共用一个数据库**（不按服务拆库），但共用库不等于可以跨服务读写彼此的表——需要别人的数据就发 RPC。服务间通信只走 RPC。

`queue` 的 handler 只做"反序列化 → 调领域 RPC → 返回 error"，业务逻辑落在领域服务里。仓库目前没有独立的定时任务服务，定时与对账需求出现时再单独设计，不要把这类逻辑塞进 `queue` 或网关。

## 服务拆分判据 `[主]`

- 实时链路要内聚：有状态的长链路留在同一个服务，不为"微服务"而外拆。
- 非实时必需的工作走异步：对账、摘要、用量结算、内容审核、资产生成。
- 长耗时任务（分钟级生成、转码）只投递任务消息，执行落在专用 worker，不阻塞 `queue` 消费。
- 新增 RPC 的部署顺序：先部署 callee，再部署 caller。

## 开发纪律 `[主]`

非 trivial 变更都要守：

1. **先规划再动手。** 新服务、新接口、跨服务调用、数据模型变更，先给出简要计划（改哪些文件、IDL 是否变更、部署顺序影响），确认边界后再写。
2. **Simplicity First。** 只实现当前任务要求的功能，不做投机性抽象，不"顺便优化"无关代码。
3. **Surgical Changes。** 只改与任务直接相关的文件。
4. **Goal-Driven Execution。** 每一步产出可验证：编译通过、测试通过、生成物一致。
5. **每完成一个逻辑单元提交一次。**

## 数据保护取舍 `[主]`

初创项目遵循"非必要不加密/不哈希"：默认使用可排查的明文字段，只有密码、验证码、手机号、身份证等高敏或需要不可逆凭证的字段才加密或哈希。IP、设备 ID、运营上下文默认明文，靠短保留周期和访问控制控风险。新增加密/哈希字段必须在设计文档里说明必要性、可逆性、排查方式和密钥管理成本。

这条与"日志不打印用户正文"不矛盾：前者是存储层的可排查性取舍，后者是日志不得成为内容的第二个副本。

## 依赖装配 `[主]`

业务依赖集中在 `biz/service/init.go`，一次装配，fail-fast：

```go
type dependencies struct {
    inventoryClient inventoryClient // 窄接口，只声明本服务用到的方法
    orderStore    orderStore
}

var deps *dependencies

// d 返回已装配依赖；未初始化时快速失败。
func d() *dependencies {
    if deps == nil {
        panic("service deps not initialized: call service.InitDeps before serving requests")
    }
    return deps
}

// InitDeps 在 main 中服务启动前调用一次；重复调用或装配失败直接 panic。
func InitDeps() { /* ... */ }

// ShutdownDeps 停止后台 worker、关闭连接；可重复调用。
func ShutdownDeps() { /* ... */ }
```

约定：

- `{method}.go` 只写编排，通过 `d()` 取依赖，不在方法内临时初始化客户端。
- 下游 client 用**窄接口**承载，只列出本服务调用的方法，便于替换和测试。
- 依赖很少的服务可以用包级变量代替 `dependencies` 聚合，但仍集中在 `init.go`。
- 网关是例外：RPC client 统一放 `infra/rpc/client.go`，由 `main` 调 `InitClient()`。

详见 [kitex-service.md](kitex-service.md)。

### 两种并存的形态 `[主]`

主参考库里两种写法都存在，**都以服务现状为准，不要互相迁移**：

| 形态 | 用在 | 写法 |
|---|---|---|
| `dependencies` + `d()` | 要注入窄接口或多个下游的服务（对话、记忆、管理员、角色、风控、短信） | `d().memoryDAO.…`、`d().characterClient.…` |
| 包级变量 | 依赖少、DAO 为主的服务（用户、文件、计费） | `service.UserDAO.…`、`service.PaymentStore.…` |

两种都要满足三条：全部集中在 `init.go`；`InitDeps` 只允许调一次，重复调用直接 panic；后台 worker（outbox、定时关单）在 `ShutdownDeps` 里停掉。包级变量形态下 `InitDeps` 用首个依赖非空判断重复初始化，`ShutdownDeps` 把 worker 变量置回 `nil`。没有后台 worker 的服务可以不写 `ShutdownDeps`。

## 公共演进：从本地 `common/` 到独立仓库 cwgokit `[主]`

公共代码经历了三个阶段，每个阶段解决的问题不同：

| 阶段 | 形态 | 解决的问题 |
|---|---|---|
| 1 | 公共代码散在各服务 `biz/` 里，两个网关各有一份 | — |
| 2 | 业务仓库内独立 module `common/`（零 Hertz）+ `hcommon/`（网关） | 单仓内不重复，边界清楚 |
| 3 | 抽成独立仓库 `cwgokit`（核心库 + `hertz/`） | 多个业务仓库共用；核心库不被 Hertz 传递依赖污染 |

对照库停在阶段 2 之前（响应信封仍在各网关 `biz/utils/`），主参考库走完了阶段 3。新仓库直接按阶段 3 的划分放代码。

**配置包是例外，不要抽走。** 主参考库曾把网关配置抽成公共库里的 `confx`，后来因为 `hz` 生成依赖 `<module>/conf` 路径又撤回各网关本地。被生成器按路径引用的包不能动。

**`pbjson` 不 import Hertz 但仍在 `cwgokit/hertz`。** 它服务的是网关 HTTP wire 语义，放在核心库会让"零 Hertz 依赖"这条边界失去意义——边界按"谁用它"划，不只按 import 划。

## 与对照库的差异

对照库没有集中装配：依赖在各个 `{method}.go` 里各自构造，DAO 也直接在 service 内 `New`。服务小时差别不大，服务变大后每加一个下游要改多个文件，且无法在启动时发现装配错误。主参考库的集中装配是为解决这个问题演进出来的，新代码一律按主参考库。

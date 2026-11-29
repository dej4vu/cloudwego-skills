# Kitex RPC 服务

业务方法怎么写、依赖怎么拿、上下文和错误怎么处理。

## 方法形状 `[主]`

生成桩固定为 `New{Method}Service(ctx)` + `Run`。只填 `Run` 的方法体，不改签名：

```go
type ListOrderService struct{ ctx context.Context }

func NewListOrderService(ctx context.Context) *ListOrderService {
    return &ListOrderService{ctx: ctx}
}

func (s *ListOrderService) Run(req *order.ListOrderReq) (resp *order.ListOrderResp, err error) {
    if req.GetUserId() == 0 {
        return nil, bizerr.New(bizerr.Params, "请求参数不完整")
    }
    items, err := d().orders.ListByUser(s.ctx, req.GetUserId())
    if err != nil {
        return nil, fmt.Errorf("list orders: %w", err)
    }
    return pack.Orders(items), nil
}
```

`handler.go` 由生成器产出，只做一行委托，不要动它。

## 流式方法：第一行必须是 stream.Context() `[主]`

生成的流式 handler 骨架是：

```go
func (s *OrderServiceImpl) WatchStream(req *order.WatchReq, stream order.OrderService_WatchStreamServer) (err error) {
    ctx := context.Background()          // ← 骨架硬编码，不透传请求 ctx
    err = service.NewWatchStreamService(ctx).Run(req, stream)
    return
}
```

所以 `Run` 的第一行必须用 stream 的上下文覆盖它，否则超时、取消、trace 全部与连接脱钩：

```go
func (s *WatchStreamService) Run(req *order.WatchReq, stream order.OrderService_WatchStreamServer) error {
    // 流式 handler 的生成骨架不透传请求 ctx；连接生命周期以 stream.Context() 为准。
    s.ctx = stream.Context()
    ...
}
```

这是骨架的设计缺陷，不是可选项。完整链路见 [streaming-sse.md](streaming-sse.md)。

## 取依赖

按服务现有形态取，不在方法内构造。编排型服务通过 `d()`：

```go
// ✅
resp, err := d().inventoryClient.ReserveStock(s.ctx, req)

// ❌ 每个方法各自初始化，无法在启动时发现配置错误，也无法替换
client := inventory.NewInventoryClient(...)
```

依赖少的服务用 `init.go` 里的包级变量（`service.OrderDAO`、`service.OrderStore`），规则同样是不在方法内构造。两种形态见 [architecture.md](architecture.md) 的"两种并存的形态"，**先 `ls` 目标服务的 `init.go` 看它用哪种，照着写，不要迁移**。

## 下游 client 用窄接口 `[主]`

编排型服务在 `init.go` 里为每个下游声明只含本服务用到方法的接口，把生成的 client 赋进去；依赖少的服务直接用 `rpc.XxxClient`，不必为了形式统一补接口：

```go
type inventoryClient interface {
    ReserveStock(ctx context.Context, req *inventory.ReserveStockReq, callOptions ...callopt.Option) (*inventory.ReserveStockResp, error)
}

type riskClient interface {
    CheckText(ctx context.Context, req *risk.CheckTextReq, callOptions ...callopt.Option) (*risk.CheckTextResp, error)
}
```

接口签名与生成 client 的方法签名一致，`rpc.InventoryClient` 可以直接赋值。好处是 service 只依赖它用到的面，换实现或写测试时不必 mock 整个 client。

接口不只为 RPC client 声明：同一个 DAO 在不同链路上用到的面也可以拆成两个窄接口（如"对话历史读取"与"轮次写入"指向同一个 DAO），便于单测注入。

## 下游 client 装配 `[主]`

`infra/rpc/client.go` 集中初始化，用统一 suite 接入服务发现、链路追踪、超时：

```go
var (
    InventoryClient inventoryservice.Client
    RiskClient   riskservice.Client
)

func InitClient() {
    suiteOpts, err := clientsuite.CommonGrpcClientSuite{
        CurrentServiceName: "order",
        RegistryAddr:       strings.Join(conf.GetConf().Registry.RegistryAddress, ","),
    }.Options()
    if err != nil {
        panic(err)
    }
    if InventoryClient, err = inventoryservice.NewClient("inventory", suiteOpts...); err != nil {
        panic(err)
    }
    if RiskClient, err = riskservice.NewClient("risk", suiteOpts...); err != nil {
        panic(err)
    }
}
```

**`Options()` 返回 `([]Option, error)`，不是 Kitex 的 `Suite` 接口。** Kitex 的 `client.WithSuite` / `server.WithSuite` 要求 `Options() []Option`，签名多了个 `error` 就编译不过。所以 cwgokit 的两个 suite 都要显式调 `.Options()`、判 `err`，再把切片展开传进去（`suiteOpts...`），不要写 `client.WithSuite(clientsuite.CommonGrpcClientSuite{...})`。

`CurrentServiceName` 和 `NewClient` 的目标服务名直接写字符串或本服务的常量，不要为了一组服务名再引一个 `consts` 包——服务名注册表属于业务契约，不进公共库。

`main` 里在 `service.InitDeps()` 之前调用（`dependencies` 形态的服务必须这样，因为 `InitDeps` 要把 client 装进去）。client 创建失败直接 panic，服务不应该带着残缺的下游启动。

## 错误 `[主]`

业务错误用 `bizerr`，带稳定码和面向用户的文案。`bizerr` 包在 `cwgokit/bizerr`，提供构造、判断和解析，并定义跨服务通用码；业务码来自各服务 IDL 生成的 `rpc_gen/kitex_gen/errno`（包名 `errno`，只放码值），两者混用：

```go
import (
    "github.com/dej4vu/cwgokit/bizerr"
    "<module>/rpc_gen/kitex_gen/errno"
)

// 业务码：来自 IDL 生成代码，按 int32 传值
return nil, bizerr.New(errno.Err_UserTokenInvalid, "登录状态无效")
// 通用码：cwgokit 自带
return nil, bizerr.New(bizerr.Params, "请求参数不完整")
```

`rpc_gen/kitex_gen/errno` 里由 protoc 生成的 `Err` 枚举自己实现了 `BizStatusErrorIface`，但只放码值，不提供构造器。构造和判断统一走 cwgokit：`bizerr.New` 接受任何 `~int32` 的码值，通用码用 `bizerr.Params`、业务码用 `errno.Err_*`，一个入口；判断错误码用 `bizerr.Is(err, code)`——`New` 返回的是 `*GRPCBizStatusError`，与裸 `Code` 不相等，`errors.Is` 只对裸 `Code` 成立。旧写法 `NewBizError` / `NewBizErrorWithExtra` / `IsBizErr` 与包名 `cwgokit/errno` 已删除，主参考库用 `make check-errno` 守护。

内部错误（DAO、下游 RPC）用 `%w` 包装后向上返回，由最外层决定映射；不要在 service 里把底层错误吞成 `nil` 或换成无信息的字符串：

```go
if err != nil {
    return nil, fmt.Errorf("failed to create user: %w", err)
}
```

错误码定义与网关侧的映射见 [errors-auth-observability.md](errors-auth-observability.md)。

## 上下文与并发 `[主]`

- 请求范围内的工作用 `s.ctx`。后台任务（outbox worker、缓存预热）才用独立的 `context.Background()`，并在 `ShutdownDeps` 里停止。
- 业务代码里起 goroutine 用 `gopool.Go`，不用裸 `go`：gopool 自带 panic recover，裸 `go` 的 panic 会拖垮进程。

```go
gopool.Go(worker.Run)
```

## 启动与关闭顺序 `[主]`

```go
func main() {
    opts := kitexInit()
    dal.Init()
    rpc.InitClient()
    service.InitDeps()
    svr := orderservice.NewServer(new(OrderServiceImpl), opts...)
    server.RegisterShutdownHook(func() { service.ShutdownDeps() })
    if err := svr.Run(); err != nil { klog.Error(err.Error()) }
}
```

硬约束只有一条：`InitDeps` 在接收请求前完成，`ShutdownDeps` 注册为 shutdown hook，先停 worker 再关连接。`rpc.InitClient()` 与 `service.InitDeps()` 的先后**按服务现状**：包级变量形态的服务多数是 `dal.Init → InitDeps → InitClient`（`InitDeps` 不依赖下游 client），`dependencies` 形态的服务反过来（它们的 `InitDeps` 要把 client 装进 `dependencies`，必须先 `InitClient`）。改一个服务时看它 `main.go` 现在的顺序，不要调换。

`kitexInit` 里的服务端 suite 同样走 `.Options()`：

```go
suiteOpts, err := serversuite.CommonServerSuite{
    CurrentServiceName: conf.GetConf().Kitex.Service,
    RegistryAddr:       conf.GetConf().Registry.RegistryAddress[0],
}.Options()
if err != nil {
    panic(err)
}
opts = append(opts, suiteOpts...)
```

日志用 Kitex 的 zap 适配器（`kitex-contrib/obs-opentelemetry/logging/zap`）写轮转文件，`BufferedWriteSyncer` 每秒 flush；shutdown hook 里先 `Sync()` 再 `ShutdownDeps()`。`svr.Run()` 失败要 `os.Exit(1)`，让编排系统感知启动失败。

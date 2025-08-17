# Go Clean Template with Gin

这是一个基于 [evrone/go-clean-template](https://github.com/evrone/go-clean-template) 改造的 **Clean Architecture + Gin** 项目模板。

## 🎯 **项目特点**

- ✅ **Clean Architecture** - 清洁架构，业务逻辑独立
- ✅ **Gin Framework** - 高性能 HTTP 框架
- ✅ **依赖注入** - 松耦合设计
- ✅ **多协议支持** - HTTP、gRPC、AMQP RPC
- ✅ **结构化日志** - 使用 zerolog
- ✅ **API 文档** - Swagger 自动生成
- ✅ **监控指标** - Prometheus 集成
- ✅ **容器化** - Docker 支持
- ✅ **测试覆盖** - 单元测试和集成测试

## 🏗️ **项目结构**

```
├── cmd/app/                    # 应用程序入口
├── config/                     # 配置文件
├── docs/                       # API 文档
├── internal/                   # 内部包
│   ├── app/                    # 应用程序配置
│   ├── controller/             # 控制器层
│   │   ├── http/              # HTTP 控制器
│   │   │   ├── middleware/    # Gin 中间件
│   │   │   └── v1/           # API v1 版本
│   │   ├── grpc/             # gRPC 控制器
│   │   └── amqp_rpc/         # AMQP RPC 控制器
│   ├── entity/                # 业务实体
│   ├── repo/                  # 数据访问层
│   │   ├── persistent/       # 持久化存储
│   │   └── webapi/           # 外部 API 调用
│   └── usecase/              # 业务逻辑层
├── pkg/                       # 公共包
│   ├── httpserver/           # HTTP 服务器
│   ├── grpcserver/           # gRPC 服务器
│   ├── logger/               # 日志包
│   └── postgres/             # PostgreSQL 连接
├── migrations/                # 数据库迁移
├── integration-test/          # 集成测试
└── nginx/                     # Nginx 配置
```

## 🚀 **快速开始**

### 环境要求

- Go 1.24+
- PostgreSQL
- RabbitMQ (可选)
- Docker (可选)

### 安装依赖

```bash
go mod tidy
```

### 环境配置

复制环境变量文件：

```bash
cp .env.example .env
```

配置环境变量：

```env
# 应用配置
APP_NAME=go-clean-template
APP_VERSION=1.0.0

# HTTP 服务器
HTTP_PORT=8080

# 日志
LOG_LEVEL=debug

# PostgreSQL
PG_URL=postgres://user:password@localhost:5432/dbname?sslmode=disable
PG_POOL_MAX=10

# gRPC
GRPC_PORT=9090

# RabbitMQ
RMQ_URL=amqp://guest:guest@localhost:5672/
RMQ_RPC_SERVER=rpc_server
RMQ_RPC_CLIENT=rpc_client

# 监控和文档
METRICS_ENABLED=true
SWAGGER_ENABLED=true
```

### 运行应用

```bash
# 开发模式
go run cmd/app/main.go

# 生产模式
go build -o bin/app cmd/app/main.go
./bin/app
```

### Docker 运行

```bash
# 构建镜像
docker build -t go-clean-template .

# 运行容器
docker-compose up -d
```

## 📚 **API 文档**

启动应用后，访问 Swagger 文档：

```
http://localhost:8080/swagger/index.html
```

## 🔧 **主要改动**

### 从 Fiber 迁移到 Gin

1. **中间件改造**
   - 创建了 `gin_middleware.go` 替代 Fiber 中间件
   - 支持日志、恢复、CORS、请求ID、Prometheus 监控

2. **路由改造**
   - 使用 Gin 的路由语法
   - 保持 Clean Architecture 结构不变

3. **HTTP 服务器改造**
   - 使用 Gin 引擎替代 Fiber 应用
   - 保持相同的接口和功能

### 中间件功能

```go
// 日志中间件
app.Use(middleware.Logger(logger))

// 恢复中间件
app.Use(middleware.Recovery(logger))

// CORS 中间件
app.Use(middleware.CORS())

// 请求ID中间件
app.Use(middleware.RequestID())

// Prometheus 监控
app.Use(middleware.Prometheus())
```

## 🧪 **测试**

```bash
# 运行单元测试
go test ./...

# 运行集成测试
docker-compose -f docker-compose-integration-test.yml up --abort-on-container-exit

# 运行基准测试
go test -bench=. ./...
```

## 📊 **监控**

访问 Prometheus 指标：

```
http://localhost:8080/metrics
```

## 🔄 **Clean Architecture 优势**

1. **业务逻辑独立** - 不依赖任何框架
2. **易于测试** - 每层都可以独立测试
3. **易于维护** - 修改影响范围可控
4. **团队协作** - 不同人可以并行开发
5. **技术无关** - 可以轻松替换技术栈

## 📝 **开发指南**

### 添加新的 API 端点

1. 在 `internal/controller/http/v1/` 创建新的控制器
2. 在 `internal/usecase/` 添加业务逻辑
3. 在 `internal/repo/` 添加数据访问层
4. 在路由中注册新的端点

### 示例：添加用户管理

```go
// internal/controller/http/v1/user.go
func (r *V1) createUser(c *gin.Context) {
    var req request.CreateUser
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    user, err := r.userUseCase.CreateUser(req.Username, req.Email)
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    
    c.JSON(http.StatusOK, user)
}
```

## 🤝 **贡献**

1. Fork 项目
2. 创建功能分支
3. 提交更改
4. 推送到分支
5. 创建 Pull Request

## 📄 **许可证**

MIT License

## 🔗 **相关链接**

- [Gin Framework](https://github.com/gin-gonic/gin)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [原项目模板](https://github.com/evrone/go-clean-template)

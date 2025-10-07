<div align="center" style="margin-bottom:20px">
  <img src="assets/logo.png" alt="booking-microservices-java-spring-boot" />
    <div align="center">
                 <a href="https://github.com/meysamhadeli/booking-microservices-java-spring-boot/blob/main/LICENSE"><img alt="build-status"          src="https://img.shields.io/github/license/meysamhadeli/booking-microservices-java-spring-boot?color=%234275f5&style=flat-square"/></a>
    </div>
</div>

> 本项目基于 [booking-microservices-java-spring-boot](https://github.com/meysamhadeli/booking-microservices-java-spring-boot) 搬运，遵循其开源协议（MIT）。

> 🚀 **一个用于构建分布式系统基础设施的实践型虚拟微服务项目，基于最新的技术与架构，例如垂直切片架构（Vertical Slice Architecture）、事件驱动架构（Event Driven Architecture）、CQRS、DDD、gRPC、MongoDB、RabbitMQ，以及 Java Spring Boot。**

> 💡 **该项目并非以商业目标为导向，重点在于技术实现层面。项目旨在通过一个示例工程展示分布式系统中的核心概念，包括消息传递、链路追踪、事件驱动架构、垂直切片架构、CQRS、DDD 和 gRPC 的综合应用。**

**该项目的 .NET 移植版本在此链接中可查看：**
🔗 [booking-microservices](https://github.com/meysamhadeli/booking-microservices)

<div>
  <a href="https://gitpod.io/#https://github.com/meysamhadeli/booking-microservices-java-spring-boot"><img alt="Open in Gitpod" src="https://gitpod.io/button/open-in-gitpod.svg"/></a>
</div>
<div>
  <a href='https://codespaces.new/meysamhadeli/booking-microservices-java-spring-boot?quickstart=1'><img alt='Open in GitHub Codespaces' src='https://github.com/codespaces/badge.svg'></a>
</div>

# 目录

* [项目目标](#项目目标)
* [计划](#计划)
* [技术与依赖库](#技术与依赖库)
* [领域与边界上下文](#领域与边界上下文)
* [项目结构](#项目结构)
* [运行方式](#运行方式)

  * [Docker Compose](#docker-compose)
  * [构建](#构建)
  * [运行](#运行)
  * [测试](#测试)
* [API 文档](#api-文档)
* [支持与反馈](#支持与反馈)
* [贡献指南](#贡献指南)
* [参考与鸣谢](#参考与鸣谢)
* [许可证](#许可证)

## 项目目标

* :sparkle: 使用 `垂直切片架构 (Vertical Slice Architecture)` 进行架构设计。
* :sparkle: 使用 `Spring MVC` 作为 Web 框架。
* :sparkle: 基于 `领域驱动设计 (DDD)` 实现微服务中的业务逻辑。
* :sparkle: 使用 `Spring AMQP` 与 `RabbitMQ` 实现事件驱动架构。
* :sparkle: 使用 `gRPC` 实现微服务之间的内部通信。
* :sparkle: 使用 `CQRS` 与 `Mediator` 模式实现命令与查询分离。
* :sparkle: 使用 `Spring Data JPA` 与 `Postgres` 进行写入端的数据持久化。
* :sparkle: 使用 `Spring Data MongoDB` 与 `MongoDB` 进行读取端的数据持久化。
* :sparkle: 使用 `Inbox Pattern` 确保消息接收方的幂等性与“精确一次”投递。
* :sparkle: 使用 `Outbox Pattern` 确保消息不会丢失，实现“至少一次”投递。
* :sparkle: 使用 `Mockito` 进行单元测试。
* :sparkle: 使用 `Testcontainers` 进行端到端与集成测试。
* :sparkle: 使用 `Spring Validator` 与验证管道行为机制。
* :sparkle: 使用 `Springdoc OpenAPI` 自动生成 OpenAPI 文档。
* :sparkle: 使用 `OpenTelemetry Collector` 收集指标、追踪与结构化日志。
* :sparkle: 使用 `Kibana` 进行日志可视化。
* :sparkle: 使用 `Jaeger` 进行分布式链路追踪。
* :sparkle: 使用 `Prometheus` 与 `Grafana` 进行监控。
* :sparkle: 使用 `Keycloak` 实现基于 OpenID-Connect 与 OAuth2 的认证与授权。
* :sparkle: 使用 `Spring Cloud Gateway` 作为微服务网关。

## 计划

> 🌀本项目仍在持续开发中，未来将不断添加新功能。🌀

未来的目标与新增功能会记录在本仓库的 [Issues](https://github.com/meysamhadeli/booking-microservices-java-spring-boot/issues) 页面中。

| 功能模块        | 状态     |
| ----------- | ------ |
| API 网关      | ✔️ 已完成 |
| Keycloak 服务 | ✔️ 已完成 |
| 航班服务        | ✔️ 已完成 |
| 乘客服务        | ✔️ 已完成 |
| 预订服务        | ✔️ 已完成 |
| 基础组件        | ✔️ 已完成 |

## 技术与依赖库

本项目使用了多个主流开源框架与库，包括但不限于：
Spring Boot、Spring AMQP、Spring Data JPA、Spring Security、Keycloak、PostgreSQL、MongoDB、OpenTelemetry、gRPC、Testcontainers、Mockito、JUnit 等。
（详细依赖请参考原英文文档）

## 领域与边界上下文

* **Keycloak Service**：身份认证与授权服务，基于 Keycloak 实现用户创建、角色权限管理及 OpenID-Connect / OAuth2 登录。
* **Flight Service**：航班信息 CRUD 服务。
* **Passenger Service**：乘客信息管理服务，包括乘客追踪与通知订阅。
* **Booking Service**：机票预订管理服务。

![](./assets/booking-microservices-java-spring-boot.png)

## 项目结构

项目采用混合架构：`Clean Architecture` + `Vertical Slice Architecture`，并基于“特性文件夹结构”（Feature Folder Structure）组织代码。

服务间通信：

* 同步通信：REST 或 gRPC
* 异步通信：RabbitMQ 或 Kafka

认证授权由独立的 Keycloak 服务完成。登录后用户获取 JWT 令牌，微服务通过该令牌进行验证与授权。

所有微服务相互解耦，支持独立开发与部署。采用“事件驱动”机制发布或订阅系统内发生的事件，实现松耦合通信与最终一致性。

<div align="center">
  <img src="./assets/vertical-slice-architecture.png" />
</div>

控制器使用 [REPR 模式](https://deviq.com/design-patterns/repr-design-pattern)，每个操作都有独立的路由、处理逻辑与中介者（Mediator）实例，确保控制器“精简且职责单一”。
通过 CQRS 模式将命令与查询分离，使系统在性能、可维护性与扩展性方面得到显著提升。

## 运行方式

> ### Docker Compose

在项目根目录运行：

```bash
docker-compose -f ./deployments/docker-compose/docker-compose.infrastructure.yaml up -d
```

> ### 构建

在每个微服务的根目录（含 pom.xml）执行：

```bash
mvn clean install
```

> ### 运行

运行服务：

```bash
mvn spring-boot:run
```

> ### 测试

执行测试：

```bash
mvn test
```

> ### API 文档

每个微服务都提供 `/swagger-ui/index.html` 接口文档页面。
项目还包含 `booking.rest` 文件，可配合 VSCode 的 [REST Client 插件](https://github.com/Huachao/vscode-restclient) 进行测试。

## 支持与反馈

如果你喜欢本项目，欢迎：

* ⭐ 收藏仓库，一起成长！

非常感谢你的支持！

## 贡献指南

感谢所有 [贡献者](https://github.com/meysamhadeli/booking-microservices-java-spring-boot/graphs/contributors)。
请遵循 [贡献指南](./CONTRIBUTION.md) 提交 Pull Request 或 Issue。

## 参考与鸣谢

* [ContosoUniversityDotNetCore-Pages](https://github.com/jbogard/ContosoUniversityDotNetCore-Pages)
* [Modular Monolith with DDD](https://github.com/kgrzybek/modular-monolith-with-ddd)
* [CQRS is simpler with Java](https://github.com/oskardudycz/cqrs-is-simpler-with-java)

## 许可证

本项目基于 MIT 协议开源，详情请查看 [LICENSE](https://github.com/meysamhadeli/booking-microservices-java-spring-boot/blob/main/LICENSE)。

---
name: enterprise-backend-springboot
description: 企业级后端开发流程（Java JDK21 + Spring Boot + Spring Security + PostgreSQL）。用于RESTful规范、权限控制、数据访问层（JPA/MyBatis）与工程化约束落地。
license: MIT
---

# 企业级后端开发流程（Spring Boot）

面向企业级交付的后端研发流程，默认 Spring Boot 3.x（JDK21），RESTful API 设计与权限控制可审计、可扩展，数据访问层优先 Spring Data JPA，也可切换 MyBatis。

## 适用场景

- 新建 Java 后端服务或拆分微服务
- 需要统一 REST 规范、鉴权模型与错误处理
- 使用 PostgreSQL 并要求连接池与性能基线

## 交付标准

- API 资源模型与路由命名一致、可演进
- 统一异常返回结构与错误码策略
- Spring Security 权限边界清晰，默认拒绝策略
- 数据访问层具备分页、审计字段、事务边界

## 技术栈基线

- Java 21
- Spring Boot 3.x
- Spring Security 6.x
- PostgreSQL
- HikariCP 连接池
- ORM：优先 JPA，必要时 MyBatis

## 工程结构建议

```
src/main/java/
  com.example.app/
    AppApplication.java
    config/
    security/
    web/
      controller/
      dto/
      advice/
    domain/
      model/
      repository/
      service/
    infra/
      persistence/
      mapper/
      migration/
```

## RESTful API 设计规范

- 资源用名词复数：`/api/v1/users`
- 使用标准 HTTP 方法与状态码
- 请求与响应 DTO 明确分离，领域模型不直接暴露
- 支持幂等：PUT/PATCH 的语义清晰
- 分页使用 `page`/`size` 或游标分页，避免大 offset

统一错误响应建议字段：
- `traceId`
- `code`
- `message`
- `details`

## 权限控制（Spring Security）

建议分层：
- 认证：JWT 或 Session，统一入口过滤器
- 授权：基于角色与权限点（scope/authority），方法级与资源级组合
- 审计：记录操作者、来源、关键操作与结果

默认策略：
- 默认拒绝，显式放行
- 匿名访问仅限健康检查与登录相关端点
- 管理能力与业务能力权限点分离

## PostgreSQL 连接池与性能基线

连接池建议：
- 使用 HikariCP
- 配置最大连接数与超时，避免默认值进入生产
- 对慢查询设置采样与告警指标

事务基线：
- 事务边界在 service 层
- 只读查询使用只读事务
- 避免在事务中做远程调用

## ORM 选择策略（JPA / MyBatis）

优先 JPA：
- 标准 CRUD
- 复杂条件使用 Specification/Querydsl 风格
- 明确 N+1 风险，默认使用批量抓取策略

使用 MyBatis：
- 极复杂 SQL 或对执行计划有强控制需求
- 报表与多表聚合查询

## 可观测性与运维约束

- 健康检查：`/actuator/health`
- 就绪检查：`/actuator/health/readiness`
- 指标：`/actuator/prometheus`
- 日志：结构化字段包含 `traceId` 与 `userId`


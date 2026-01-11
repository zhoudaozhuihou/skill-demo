---
name: enterprise-testing
description: 企业级测试流程配置与落地（Jest+RTL、JUnit5+Mockito、RestAssured/Postman、Cypress/Selenium）。用于分层测试策略、目录规范与覆盖率门禁。
license: MIT
---

# 企业级测试流程

建立分层测试金字塔，保障交付质量与回归效率：前端单测、后端单测、API 集成测试、端到端 E2E 测试，并将覆盖率与质量门禁纳入 CI。

## 测试分层策略

- 单元测试：快速、稳定、无外部依赖
- 集成测试：验证模块间协作与数据库交互
- API 测试：验证契约、鉴权、错误码、幂等
- E2E：覆盖核心业务路径与关键回归场景

## 前端（Jest + React Testing Library）

规范：
- 测试用户行为而非实现细节
- 以可访问性查询优先，其次稳定的 `data-testid`
- Mock 网络请求，避免真实后端依赖

目录建议：

```
src/
  __tests__/
  shared/
  features/
```

## 后端（JUnit5 + Mockito）

规范：
- service 层单测以业务行为为中心
- repository 层测试与数据库隔离或使用 Testcontainers
- 重要边界条件必须覆盖：鉴权失败、并发更新、幂等重复请求

## API 集成测试（RestAssured / Postman）

目标：
- 覆盖关键资源的 CRUD 与权限矩阵
- 验证错误响应结构与错误码一致性
- 验证分页、排序与过滤契约

## E2E（Cypress / Selenium）

规范：
- 覆盖核心链路：登录、关键业务流程、权限隔离
- 测试数据可控：使用独立测试环境与可重置数据
- 失败即产出可复现信息：截图、视频、请求日志

## 覆盖率门禁

建议门槛：
- 单元测试行覆盖率与分支覆盖率都有阈值
- 关键模块阈值高于非关键模块
- 新增代码覆盖率不得低于基线


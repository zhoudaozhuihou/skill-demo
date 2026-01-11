---
name: enterprise-database-postgresql
description: 企业级PostgreSQL数据库设计与迁移流程。用于Schema建模、索引与约束策略、Flyway/Liquibase迁移、连接池调优与性能基线。
license: MIT
---

# 企业级数据库管理流程（PostgreSQL）

聚焦 PostgreSQL 的可演进 Schema 设计与迁移交付，保证可回滚、可审计、可扩展，并提供连接池与性能优化基线。

## 适用场景

- 设计新系统的数据模型与表结构
- 引入 Flyway 或 Liquibase 做版本化迁移
- 生产性能问题定位与索引优化

## Schema 设计原则

- 业务主键与外部暴露 ID 分离（内部 bigint/uuid，外部可用 uuid）
- 所有核心表具备审计字段：`created_at`、`updated_at`、`created_by`、`updated_by`
- 明确约束优先级：NOT NULL、UNIQUE、FK、CHECK
- 优先用数据库约束保证数据一致性

## 索引策略

- 写清楚查询模式再建索引
- 组合索引按过滤字段优先，其次排序字段
- 对热查询使用覆盖索引或 INCLUDE
- 对 JSONB 查询使用 GIN，并限制字段范围

## 迁移方案（Flyway / Liquibase）

迁移交付要求：
- 迁移脚本必须可重复执行或具备幂等保护
- 迁移脚本必须在 CI 中验证可执行
- 生产迁移默认不允许破坏性变更直接上线

零停机迁移流程：
1. 新增字段（允许为空）
2. 发布双写代码
3. 分批回填数据
4. 发布读新字段代码
5. 清理旧字段

## 连接池配置与优化

推荐使用 HikariCP：
- 最大连接数按数据库资源与服务实例数综合评估
- 设置连接超时与空闲连接回收
- 监控连接池等待时间与活跃连接数

## 性能排查基线

- 使用 `EXPLAIN (ANALYZE, BUFFERS)` 评估执行计划
- 对慢查询启用采样与阈值告警
- 定期分析表膨胀与索引膨胀


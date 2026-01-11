---
name: enterprise-frontend-react
description: 企业级前端开发流程（React + Material UI + TailwindCSS + Vite）。用于搭建工程化脚手架、组件模块化规范、ESLint/Prettier质量门禁与构建发布流程。
license: MIT
---

# 企业级前端开发流程（React）

面向企业级可维护性与可扩展性的前端研发流程，默认以 React + TypeScript 为主，样式方案采用 Material UI 组件体系并结合 TailwindCSS 进行布局与快速样式表达，构建链路优先使用 Vite。

## 适用场景

- 新建或重构企业级 React Web 应用
- 需要统一 UI 体系（Material UI）与原子化样式（TailwindCSS）
- 需要明确模块化组件规范、工程约束与质量门禁

## 交付标准

- 可运行的 React 应用工程结构
- 明确的模块边界与组件分层规范
- ESLint + Prettier 可执行且与 CI 集成
- Vite 构建链路可扩展到多环境配置

## 技术栈约束

- React 18+，TypeScript
- Material UI（MUI）与 TailwindCSS 并存
- 构建工具默认 Vite（仅在特殊需求下切换 Webpack）

## 工程初始化（Vite 优先）

建议使用如下结构组织源码，按“领域模块”拆分并控制跨模块依赖。

```
src/
  app/
    providers/
    router/
    store/
  shared/
    ui/
    lib/
    api/
    config/
  features/
  entities/
  pages/
  widgets/
```

## UI 与样式规范（MUI + Tailwind）

- MUI 负责可复用业务组件、表单控件、主题体系与可访问性基线
- Tailwind 负责布局、间距、排版与少量一次性样式
- 主题与设计令牌集中在 `src/shared/config/theme`，禁止在组件内散落硬编码色值

## 组件模块化规范

- `shared/ui`：无业务含义的基础组件，可跨领域复用
- `entities`：领域实体的展示与编辑能力，围绕聚合根组织
- `features`：可交付的用户能力，组合 entities 与 shared
- `widgets`：页面级可复用区块
- `pages`：路由入口与页面编排

组件要求：
- Props 必须可序列化，避免传入不稳定引用导致渲染抖动
- 统一导出入口 `index.ts`，对外暴露受控 API
- 禁止跨层级反向依赖（shared 不依赖 feature/entity/page）

## ESLint/Prettier 质量门禁

质量门禁目标：
- 统一格式化：Prettier
- 统一规范：ESLint（TypeScript、React Hooks、Import Order）
- 失败即阻断 CI

建议脚本约定：

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier . --write",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "build": "vite build"
  }
}
```

## 构建与环境配置（Vite）

- `.env`, `.env.development`, `.env.production` 管理环境变量
- 只以 `VITE_` 前缀暴露到前端
- 构建产物与源映射策略按环境区分，生产默认关闭 sourcemap

## 可测试性与可观测性约束

- 组件优先可测试：对外仅通过 props 与事件交互
- 为关键交互提供稳定选择器（建议 `data-testid`）
- API 请求统一走 `src/shared/api` 并做错误边界处理

## 代码评审清单

- 是否存在跨层级反向依赖
- 是否引入了与 MUI/Tailwind 冲突的全局样式
- 是否在 `shared/ui` 引入业务语义
- 是否为新能力提供单元测试与必要的可访问性属性


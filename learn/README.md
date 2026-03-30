# Vue.js 3 源码学习教程

> 由浅入深，带你彻底理解 Vue.js 3 核心原理

## 📖 教程简介

本教程基于 Vue.js 3 源码仓库（v3.5.x），从最基础的概念出发，逐步深入到 Vue 的核心实现细节。每一章都力求做到**通俗易懂、有理有据**，不仅告诉你"是什么"，更解释"为什么这么设计"。

## 🗺️ 学习路线图

```mermaid
graph TD
    A[开始学习] --> B[第1章: 仓库全景概览]
    B --> C[第2章: 响应式基础]
    C --> D[第3章: 响应式进阶]
    D --> E[第4章: 虚拟 DOM]
    E --> F[第5章: 渲染器]
    F --> G[第6章: 组件系统]
    G --> H[第7章: 编译器]
    H --> I[第8章: SFC 编译]
    I --> J[第9章: Runtime DOM]
    J --> K[第10章: 工程化生态]
    K --> L[🎉 恭喜毕业!]

    style A fill:#4fc08d,color:#fff
    style L fill:#4fc08d,color:#fff
    style B fill:#35495e,color:#fff
    style C fill:#35495e,color:#fff
    style D fill:#35495e,color:#fff
    style E fill:#35495e,color:#fff
    style F fill:#35495e,color:#fff
    style G fill:#35495e,color:#fff
    style H fill:#35495e,color:#fff
    style I fill:#35495e,color:#fff
    style J fill:#35495e,color:#fff
    style K fill:#35495e,color:#fff
```

## 📚 章节目录

| 章节 | 标题 | 难度 | 核心内容 |
|------|------|------|----------|
| [第 1 章](./01-overview.md) | 仓库全景概览 | ⭐ | 目录结构、包关系、架构设计理念 |
| [第 2 章](./02-reactivity-basics.md) | 响应式基础 | ⭐⭐ | `ref()`、`reactive()`、Proxy 代理原理 |
| [第 3 章](./03-reactivity-advanced.md) | 响应式进阶 | ⭐⭐⭐ | Effect、Dep、依赖收集与触发、computed、watch |
| [第 4 章](./04-virtual-dom.md) | 虚拟 DOM | ⭐⭐ | VNode 结构、为什么需要虚拟 DOM、创建与类型 |
| [第 5 章](./05-renderer.md) | 渲染器 | ⭐⭐⭐⭐ | patch 算法、Diff、挂载与更新、Key 的作用 |
| [第 6 章](./06-component-system.md) | 组件系统 | ⭐⭐⭐ | 组件实例、生命周期、Composition API、createApp |
| [第 7 章](./07-compiler.md) | 编译器 | ⭐⭐⭐⭐ | 解析、转换、代码生成三阶段流水线 |
| [第 8 章](./08-compiler-sfc.md) | SFC 编译 | ⭐⭐⭐ | `.vue` 文件编译、`<script setup>`、样式作用域 |
| [第 9 章](./09-runtime-dom.md) | Runtime DOM | ⭐⭐⭐ | 浏览器 DOM 操作、事件处理、指令实现 |
| [第 10 章](./10-ecosystem.md) | 工程化生态 | ⭐⭐ | 构建系统、测试体系、开发工具链 |

## 🎯 学习建议

### 适合谁？

- 有一定 Vue 3 使用经验，想深入理解原理的开发者
- 想参与 Vue 开源贡献的开发者
- 对前端框架设计感兴趣的工程师

### 前置知识

- JavaScript / TypeScript 基础
- 了解 ES6+ 语法（Proxy、Reflect、WeakMap、Symbol 等）
- 使用过 Vue 3 的基本 API（ref、reactive、computed 等）

### 学习方法

1. **按顺序阅读**：章节之间有递进关系，建议按序学习
2. **动手实践**：每章提到的代码，建议在源码中对照查看
3. **画思维导图**：将每章核心概念整理成自己的思维导图
4. **调试源码**：克隆仓库后，通过 `pnpm dev` 启动调试模式，设置断点跟踪流程

### 如何调试源码

```bash
# 1. 克隆仓库
git clone https://github.com/vuejs/core.git vue-core
cd vue-core

# 2. 安装依赖
pnpm install

# 3. 启动开发模式（以 vue 包为例）
pnpm dev

# 4. 在 packages-private/sfc-playground 中运行 SFC 交互式环境
pnpm dev-sfc
```

## 🏗️ 核心架构一览

Vue 3 的整体架构遵循了**分层解耦**的设计理念：

```mermaid
graph BT
    shared["@vue/shared<br/>通用工具函数"]

    reactivity["@vue/reactivity<br/>响应式系统"]
    reactivity --> shared

    runtime_core["@vue/runtime-core<br/>运行时核心（平台无关）"]
    runtime_core --> reactivity
    runtime_core --> shared

    runtime_dom["@vue/runtime-dom<br/>浏览器运行时"]
    runtime_dom --> runtime_core

    compiler_core["@vue/compiler-core<br/>编译器核心（平台无关）"]
    compiler_core --> shared

    compiler_dom["@vue/compiler-dom<br/>浏览器编译器"]
    compiler_dom --> compiler_core

    compiler_sfc["@vue/compiler-sfc<br/>SFC 编译器"]
    compiler_sfc --> compiler_core
    compiler_sfc --> compiler_dom

    vue["vue<br/>完整构建版"]
    vue --> runtime_dom
    vue --> compiler_dom

    style shared fill:#f9f,stroke:#333
    style reactivity fill:#bbf,stroke:#333
    style runtime_core fill:#bfb,stroke:#333
    style runtime_dom fill:#bfb,stroke:#333
    style compiler_core fill:#fbf,stroke:#333
    style compiler_dom fill:#fbf,stroke:#333
    style compiler_sfc fill:#fbf,stroke:#333
    style vue fill:#ff9,stroke:#333
```

**设计理念**：每一层只依赖下层，不会反向依赖。这就像盖楼一样 —— 地基（shared）→ 水电系统（reactivity）→ 结构框架（runtime-core）→ 外墙装修（runtime-dom）。这种分层使得每个包都可以独立使用，比如你可以只用 `@vue/reactivity` 来做状态管理，而不需要整个 Vue。

## 📝 文档约定

- 🔑 **关键概念**：用粗体标记
- 💡 **生活化比喻**：帮助理解抽象概念
- 📦 **源码位置**：标注对应的文件路径
- 🎯 **核心要点**：每节末尾总结

---

> 💚 本教程持续更新中，欢迎 Star 和提出改进建议！

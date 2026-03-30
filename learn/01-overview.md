# 第 1 章：仓库全景概览

> 在深入学习 Vue 源码之前，我们需要先对整个项目有一个宏观的认识。就像你去一个新城市，先看地图搞清楚东南西北，再去探索每条街巷。

## 1.1 Vue 3 是什么？

Vue.js 是一个用于构建用户界面的 JavaScript 框架。但它不是一个"大泥球"，而是由**多个精心设计的小包**组成的**模块化系统**。

💡 **生活比喻**：如果把 Vue 比作一辆汽车，那么：
- **响应式系统（reactivity）** = 发动机 —— 驱动数据变化
- **编译器（compiler）** = 翻译官 —— 把模板翻译成机器能懂的指令
- **运行时（runtime）** = 底盘和车身 —— 把一切组装起来让它跑
- **渲染器（renderer）** = 轮子和方向盘 —— 实际操作 DOM（或其他平台）

## 1.2 仓库目录结构

```
vue-core/
├── packages/                    # 🔑 核心源码目录（每个子目录是一个独立的 npm 包）
│   ├── vue/                     # 完整构建版，用户最终引入的包
│   ├── reactivity/              # 响应式系统（可独立使用）
│   ├── runtime-core/            # 运行时核心（平台无关）
│   ├── runtime-dom/             # 浏览器运行时
│   ├── runtime-test/            # 测试用运行时
│   ├── compiler-core/           # 编译器核心（平台无关）
│   ├── compiler-dom/            # 浏览器编译器
│   ├── compiler-sfc/            # SFC（.vue 文件）编译器
│   ├── compiler-ssr/            # SSR 编译器
│   ├── server-renderer/         # 服务端渲染
│   ├── shared/                  # 通用工具函数
│   └── vue-compat/              # Vue 2 兼容层
│
├── packages-private/            # 内部开发工具（不发布到 npm）
│   ├── sfc-playground/          # SFC 交互式编辑器
│   ├── template-explorer/       # 模板编译结果查看器
│   └── dts-test/                # TypeScript 类型测试
│
├── scripts/                     # 构建和开发脚本
├── rollup.config.js             # 生产环境构建配置
├── vitest.config.ts             # 测试配置
└── package.json                 # 工作区根配置
```

## 1.3 每个包的职责

### 📦 核心包关系图

```mermaid
graph LR
    subgraph 用户代码
        User["你的 Vue 应用"]
    end

    subgraph 编译时
        SFC["compiler-sfc<br/>.vue 文件编译"]
        CD["compiler-dom<br/>DOM 模板编译"]
        CC["compiler-core<br/>编译器核心"]
        CSSR["compiler-ssr<br/>SSR 编译"]
    end

    subgraph 运行时
        RD["runtime-dom<br/>浏览器运行时"]
        RC["runtime-core<br/>运行时核心"]
        RE["reactivity<br/>响应式引擎"]
    end

    subgraph 基础
        SH["shared<br/>工具函数"]
    end

    User --> |import vue| RD
    SFC --> CD
    SFC --> CC
    CD --> CC
    CSSR --> CC
    RD --> RC
    RC --> RE
    CC --> SH
    RC --> SH
    RE --> SH

    style User fill:#4fc08d,color:#fff
    style RE fill:#42b883,color:#fff
    style RC fill:#35495e,color:#fff
    style RD fill:#35495e,color:#fff
```

### 各包详细说明

| 包名 | npm 名称 | 说明 |
|------|----------|------|
| `shared` | `@vue/shared` | 所有包共享的工具函数（类型判断、对象操作等），就像一个"公共工具箱" |
| `reactivity` | `@vue/reactivity` | 响应式系统核心，实现了 `ref()`、`reactive()`、`computed()`、`watch()` 等。**可独立使用**，不依赖 Vue 其他部分 |
| `runtime-core` | `@vue/runtime-core` | 平台无关的运行时核心：组件系统、虚拟 DOM、生命周期、渲染器抽象等。它不知道"DOM"是什么 |
| `runtime-dom` | `@vue/runtime-dom` | 浏览器端的具体实现：DOM 操作、事件处理、`<Transition>` 等内置组件 |
| `compiler-core` | `@vue/compiler-core` | 平台无关的编译器核心：模板解析（Parse）→ AST 转换（Transform）→ 代码生成（Codegen） |
| `compiler-dom` | `@vue/compiler-dom` | 浏览器端的编译器扩展：HTML 解析规则、DOM 特有指令转换（`v-html`、`v-show` 等） |
| `compiler-sfc` | `@vue/compiler-sfc` | `.vue` 单文件组件编译器：将 `<template>`、`<script>`、`<style>` 分别编译 |
| `vue` | `vue` | 最终用户引入的包，组合了 runtime-dom + compiler-dom |

## 1.4 核心设计理念

### 理念一：平台无关（Platform Agnostic）

Vue 3 把"做什么"和"怎么做"分开了：

```mermaid
graph TB
    subgraph "做什么（平台无关）"
        RC2["runtime-core<br/>计算出需要的更新"]
        CC2["compiler-core<br/>模板编译逻辑"]
    end

    subgraph "怎么做（平台相关）"
        RD2["runtime-dom<br/>用 DOM API 实际更新"]
        CD2["compiler-dom<br/>HTML 特有规则"]
        RT["runtime-test<br/>用 JS 对象模拟"]
        Custom["自定义渲染器<br/>Canvas? WebGL?"]
    end

    RC2 --> RD2
    RC2 --> RT
    RC2 --> Custom
    CC2 --> CD2
```

💡 **为什么这么设计？**

想象你开了一家快递公司：
- **runtime-core** 相当于"调度中心" —— 它决定哪个包裹送去哪里
- **runtime-dom** 相当于"快递小哥（步行）" —— 用脚走路去送
- **runtime-test** 相当于"快递小哥（开车）" —— 用车去送
- 你还可以招一个"无人机小哥" —— 自定义渲染器

调度中心不关心你用什么方式送，它只管分配任务。这样的好处是：**换一种"送"的方式，调度逻辑完全不用改**。

### 理念二：编译时优化

Vue 3 的一大特色是**在编译阶段就做大量优化**，减少运行时的工作量：

```mermaid
sequenceDiagram
    participant T as 模板 Template
    participant C as 编译器 Compiler
    participant R as 运行时 Runtime
    participant D as DOM

    T->>C: <div :class="cls">{{ msg }}</div>
    Note over C: 静态分析：<br/>div 标签不变 ✅<br/>class 是动态的 ⚡<br/>文本是动态的 ⚡
    C->>R: 生成优化后的渲染函数<br/>（附带 PatchFlag 标记）
    R->>D: 更新时只比对标记的<br/>动态部分，跳过静态内容
```

💡 **生活比喻**：就像考试前老师划重点 —— 编译器帮你划出"哪些会变"，运行时只需要关注这些重点，不用把整本书都复习一遍。

### 理念三：Monorepo 架构

所有包都在一个仓库中管理，好处是：

1. **统一版本**：所有包的版本号一致，不会出现兼容性问题
2. **代码复用**：`shared` 包里的工具函数各包都能用
3. **原子提交**：一个 PR 可以同时修改多个包，保证一致性
4. **简化测试**：可以跨包测试，确保整体行为正确

## 1.5 两条核心流水线

Vue 3 的工作可以简化为**两条流水线**：

### 流水线一：编译时（Build Time）

```mermaid
graph LR
    A[".vue 文件"] --> B["compiler-sfc<br/>拆分三个块"]
    B --> C["compiler-dom<br/>编译 template"]
    B --> D["compileScript<br/>编译 script"]
    B --> E["compileStyle<br/>编译 style"]
    C --> F["渲染函数 JS"]
    D --> F
    E --> G["CSS 文件"]
```

这一步发生在 `vite build` 或 `webpack` 打包时，由构建工具调用 `@vue/compiler-sfc`。

### 流水线二：运行时（Runtime）

```mermaid
graph TD
    A["createApp(组件)"] --> B["创建应用实例"]
    B --> C["app.mount('#app')"]
    C --> D["创建组件实例"]
    D --> E["执行 setup()"]
    E --> F["建立响应式状态"]
    F --> G["执行渲染函数"]
    G --> H["生成 VNode 树"]
    H --> I["patch 到真实 DOM"]
    I --> J["页面显示 🎉"]

    J --> K{"数据变化?"}
    K -->|是| L["触发响应式更新"]
    L --> G
    K -->|否| M["等待..."]
```

## 1.6 源码阅读路线建议

```mermaid
graph TD
    Start["开始"] --> Step1["1⃣ shared 包<br/>了解基础工具"]
    Step1 --> Step2["2⃣ reactivity 包<br/>理解响应式原理"]
    Step2 --> Step3["3⃣ runtime-core 包<br/>VNode 和组件"]
    Step3 --> Step4["4⃣ runtime-dom 包<br/>DOM 操作"]
    Step4 --> Step5["5⃣ compiler-core 包<br/>编译器原理"]
    Step5 --> Step6["6⃣ compiler-dom 包<br/>DOM 编译扩展"]
    Step6 --> Step7["7⃣ compiler-sfc 包<br/>SFC 编译"]
    Step7 --> End["✅ 融会贯通"]

    style Start fill:#4fc08d,color:#fff
    style End fill:#4fc08d,color:#fff
```

**为什么是这个顺序？**

1. **shared** 最简单，就是一些工具函数，几分钟就能看完
2. **reactivity** 是 Vue 的灵魂，且可以独立理解，不依赖其他包
3. **runtime-core** 在 reactivity 基础上构建组件系统
4. **runtime-dom** 是 runtime-core 的浏览器实现
5. **compiler** 系列相对独立，理解了运行时后再看编译器会更清晰

## 1.7 本章小结

🎯 **核心要点**：

1. Vue 3 是一个 **Monorepo**，由约 12 个包组成
2. 核心思想是**分层解耦** —— 平台无关层 + 平台实现层
3. 两大流水线：**编译时**（模板 → 渲染函数）和 **运行时**（响应式 → 虚拟 DOM → 真实 DOM）
4. 阅读源码建议从 `shared` → `reactivity` → `runtime` → `compiler` 的顺序

---

下一章：[第 2 章：响应式基础](./02-reactivity-basics.md) →

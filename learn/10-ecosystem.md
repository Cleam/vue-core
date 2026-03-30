# 第 10 章：工程化生态 —— 构建、测试与开发工具

> Vue 3 不仅是一个框架，更是一个精心设计的工程化项目。本章带你了解它的构建系统、测试体系和开发工具链。

## 10.1 Monorepo 架构

### 为什么选择 Monorepo？

Vue 3 使用 **pnpm workspace** 管理 12+ 个包的 Monorepo 架构。

```mermaid
graph TD
    subgraph "Monorepo（Vue 3 的选择 ✅）"
        M1["一个仓库"]
        M1 --> M2["统一版本发布"]
        M1 --> M3["跨包原子提交"]
        M1 --> M4["共享开发配置"]
        M1 --> M5["简化依赖管理"]
    end

    subgraph "Multi-repo（传统方式）"
        R1["多个仓库"]
        R1 --> R2["版本同步困难"]
        R1 --> R3["跨库改动复杂"]
        R1 --> R4["配置各自维护"]
        R1 --> R5["依赖地狱"]
    end

    style M1 fill:#4fc08d,color:#fff
    style R1 fill:#f66,color:#fff
```

💡 **生活比喻**：Monorepo 就像"一家人住在同一个院子里"。虽然每家有自己的房间（包），但共享院子里的设施（构建工具、TypeScript 配置）。搬家时一起搬（统一发版），有事好商量（跨包 PR）。

### pnpm workspace 配置

```yaml
# pnpm-workspace.yaml
packages:
  - 'packages/*'
  - 'packages-private/*'
```

```json
// package.json（根目录）
{
  "private": true,
  "version": "3.5.31",
  "packageManager": "pnpm@10.33.0",
  "engines": {
    "node": ">=20.0.0"
  }
}
```

### 包之间的引用

```json
// packages/runtime-dom/package.json
{
  "dependencies": {
    "@vue/runtime-core": "workspace:*",
    "@vue/shared": "workspace:*"
  }
}
```

`workspace:*` 表示引用同一 workspace 中的包，而不是从 npm 下载。

## 10.2 构建系统

### 构建工具栈

```mermaid
graph LR
    subgraph "构建工具"
        R["Rollup<br/>生产构建"]
        E["ESBuild<br/>快速转译"]
        S["SWC<br/>代码压缩"]
        V["Vite<br/>开发服务器"]
    end

    subgraph "输出格式"
        G["Global (IIFE)<br/>CDN &lt;script&gt; 标签"]
        EM["ESM-Bundler<br/>给 Vite/Webpack"]
        EB["ESM-Browser<br/>浏览器直接导入"]
        CJ["CJS<br/>Node.js 使用"]
    end

    R --> G
    R --> EM
    R --> EB
    R --> CJ

    style R fill:#42b883,color:#fff
```

### 多种构建格式

每个包会输出多种格式，适配不同使用场景：

| 格式 | 文件名 | 使用场景 | 特点 |
|------|--------|----------|------|
| **Global** | `vue.global.js` | `<script>` 标签直接引入 | 包含所有依赖 |
| **ESM-Bundler** | `vue.esm-bundler.js` | Vite / Webpack 打包 | 外部化依赖 |
| **ESM-Browser** | `vue.esm-browser.js` | `<script type="module">` | 包含所有依赖 |
| **CJS** | `vue.cjs.js` | Node.js require() | CommonJS 格式 |
| **Runtime-only** | `vue.runtime.*.js` | 模板预编译的项目 | 不含编译器，更小 |

```mermaid
graph TD
    BUILD["pnpm build"]
    BUILD --> |"vue 包"| VUE["vue/dist/"]
    VUE --> G1["vue.global.js (开发)"]
    VUE --> G2["vue.global.prod.js (生产)"]
    VUE --> E1["vue.esm-bundler.js"]
    VUE --> E2["vue.esm-browser.js"]
    VUE --> R1["vue.runtime.global.js"]
    VUE --> R2["vue.runtime.esm-bundler.js"]
    VUE --> C1["vue.cjs.js"]

    style BUILD fill:#42b883,color:#fff
```

### 开发 vs 生产构建

```javascript
// 开发模式下的代码
if (__DEV__) {
  // 这段代码只在开发环境存在
  warn(`Component ${name} is missing template or render function.`)
}

// 生产构建时，__DEV__ 被替换为 false
if (false) {
  // 这段代码会被 tree-shaking 移除
  warn(...)
}
```

### Feature Flags（特性标志）

```javascript
// 通过编译时常量控制特性
if (__FEATURE_OPTIONS_API__) {
  // Options API 的相关代码
  // 如果项目只用 Composition API，可以在构建时关掉
  // 减小打包体积
}

if (__FEATURE_SUSPENSE__) {
  // Suspense 相关代码
  // 实验性特性，可以开关
}
```

用户可以在 Vite 配置中设置这些 flags：

```javascript
// vite.config.js
export default {
  define: {
    __VUE_OPTIONS_API__: false,     // 关闭 Options API 支持
    __VUE_PROD_DEVTOOLS__: false,   // 关闭生产环境 DevTools
  }
}
```

## 10.3 测试体系

### 测试框架：Vitest

```mermaid
graph TD
    T["Vitest 测试框架"]
    T --> U["单元测试<br/>各包独立测试"]
    T --> E2E["E2E 测试<br/>端到端场景"]
    T --> TS["类型测试<br/>TypeScript 类型正确性"]

    U --> UR["reactivity<br/>packages/reactivity/__tests__/"]
    U --> UC["compiler-core<br/>packages/compiler-core/__tests__/"]
    U --> URC["runtime-core<br/>packages/runtime-core/__tests__/"]
    U --> URD["runtime-dom<br/>packages/runtime-dom/__tests__/"]

    style T fill:#42b883,color:#fff
```

### 测试配置

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    projects: [
      'packages/*/vitest.config.ts',       // 各包的单元测试
      'packages-private/*/vitest.config.ts' // 私有包的测试
    ]
  }
})
```

### 测试示例

```typescript
// packages/reactivity/__tests__/ref.spec.ts
import { ref, isRef, unref, reactive } from '../src'

describe('ref', () => {
  it('should hold a value', () => {
    const a = ref(1)
    expect(a.value).toBe(1)
    a.value = 2
    expect(a.value).toBe(2)
  })

  it('should be reactive', () => {
    const a = ref(1)
    let dummy
    effect(() => {
      dummy = a.value
    })
    expect(dummy).toBe(1)
    a.value = 2
    expect(dummy).toBe(2)
  })

  it('should auto-unwrap when nested in reactive', () => {
    const a = ref(1)
    const obj = reactive({ a })
    expect(obj.a).toBe(1)  // 自动解包
  })
})
```

### 编译器快照测试

编译器测试使用**快照**来验证编译结果的正确性：

```typescript
// packages/compiler-core/__tests__/transforms/vIf.spec.ts
test('v-if', () => {
  const { code } = compile(`<div v-if="ok">hello</div>`)

  // 快照比对：确保编译结果与之前一致
  expect(code).toMatchSnapshot()
})
```

快照文件保存了预期的编译结果，如果代码修改导致编译结果变化，测试会失败，提醒开发者确认变化是否符合预期。

### 运行测试

```bash
# 运行所有测试
pnpm test

# 运行特定包的测试
pnpm test -- packages/reactivity

# 运行带覆盖率的测试
pnpm test-coverage

# 监听模式（修改后自动重跑）
pnpm vitest --watch
```

## 10.4 开发工具

### 开发模式

```bash
# 启动单包的开发构建（监听文件变化）
pnpm dev
# 默认构建 vue 包，格式为 global

# 指定包和格式
pnpm dev -- --filter reactivity --format esm-bundler
```

### SFC Playground

```bash
# 启动 SFC 交互式编辑器
pnpm dev-sfc
```

这是一个浏览器内的 Vue SFC 编辑器，可以：
- 实时编辑 `.vue` 文件
- 查看编译后的 JavaScript
- 在浏览器中直接预览效果

### Template Explorer

```bash
# 启动模板编译器可视化工具
pnpm dev-compiler
```

用于查看模板编译的中间结果（AST、优化后的代码），对理解编译器非常有帮助。

```mermaid
graph LR
    TE["Template Explorer"]
    TE --> IN["输入模板"]
    TE --> OUT["输出渲染函数"]
    TE --> AST["查看 AST"]
    TE --> OPT["查看优化标记"]

    style TE fill:#42b883,color:#fff
```

## 10.5 代码质量保障

### ESLint + Prettier

```mermaid
graph LR
    CODE["代码修改"] --> GIT["git commit"]
    GIT --> HOOK["pre-commit hook"]
    HOOK --> LINT["ESLint 检查"]
    HOOK --> FMT["Prettier 格式化"]
    LINT --> |"通过"| MSG["commit-msg hook"]
    MSG --> CONV["检查 Commit 格式<br/>type(scope): description"]
    CONV --> |"通过"| DONE["提交成功 ✅"]

    LINT --> |"失败"| FAIL["❌ 提交被阻止"]
    CONV --> |"失败"| FAIL

    style DONE fill:#4fc08d,color:#fff
    style FAIL fill:#f66,color:#fff
```

### Commit Convention

Vue 使用约定式提交（Conventional Commits）：

```
fix(reactivity): fix dep tracking in computed

feat(compiler-sfc): support defineModel macro

perf(runtime-core): optimize patch algorithm

docs: update contributing guide

chore: update dev dependencies
```

| 类型 | 含义 |
|------|------|
| `fix` | 修复 Bug |
| `feat` | 新功能 |
| `perf` | 性能优化 |
| `refactor` | 重构（不影响功能） |
| `docs` | 文档修改 |
| `chore` | 工具链/构建变更 |
| `test` | 测试相关 |

### TypeScript 类型检查

```bash
# 类型检查
pnpm check

# 生成 .d.ts 类型声明文件
pnpm build-dts
```

Vue 的类型系统非常复杂，有专门的类型测试包 `packages-private/dts-test/` 来验证公开 API 的类型正确性。

## 10.6 发布流程

```mermaid
graph TD
    A["开发完成"] --> B["pnpm test"]
    B --> C["pnpm build"]
    C --> D["pnpm build-dts"]
    D --> E["版本号更新"]
    E --> F["生成 CHANGELOG"]
    F --> G["npm publish"]
    G --> H["git tag"]
    H --> I["GitHub Release"]

    style A fill:#42b883,color:#fff
    style I fill:#4fc08d,color:#fff
```

### 版本管理

所有包共享一个版本号（如 `3.5.31`），确保兼容性。

### 包大小监控

```bash
# 检查包大小
pnpm size

# 输出各包的压缩后大小
# vue.global.prod.js: ~40KB (gzip)
# vue.runtime.global.prod.js: ~25KB (gzip)
```

每次 PR 都会检查包大小变化，确保不会无意中引入体积膨胀。

## 10.7 开发者贡献指南

### 环境准备

```bash
# 1. Fork 并克隆仓库
git clone https://github.com/your-name/vue-core.git
cd vue-core

# 2. 安装 pnpm（如果没有）
npm install -g pnpm

# 3. 安装依赖
pnpm install

# 4. 开发
pnpm dev

# 5. 测试
pnpm test
```

### 贡献流程

```mermaid
graph TD
    A["Fork 仓库"] --> B["创建分支<br/>git checkout -b fix/xxx"]
    B --> C["修改代码"]
    C --> D["添加/更新测试"]
    D --> E["运行测试<br/>pnpm test"]
    E --> F["提交<br/>遵循 Commit Convention"]
    F --> G["推送并创建 PR"]
    G --> H["CI 检查"]
    H --> I["代码审查"]
    I --> J["合并 🎉"]

    style A fill:#42b883,color:#fff
    style J fill:#4fc08d,color:#fff
```

### 推荐的 VS Code 插件

- **Vue - Official**：Vue 语言支持
- **ESLint**：代码检查
- **Prettier**：代码格式化

## 10.8 调试技巧

### 在源码中设断点

```bash
# 1. 启动开发构建（带 sourcemap）
pnpm dev

# 2. 在浏览器中打开开发者工具
# 3. 在 Sources 面板中找到 packages/xxx/src/
# 4. 设置断点
```

### 使用 SFC Playground 调试

```bash
# 启动 playground
pnpm dev-sfc

# 在 playground 中编写组件
# 观察编译输出
# 使用浏览器开发者工具在运行时代码中设断点
```

### 调试编译器

```bash
# 启动 Template Explorer
pnpm dev-compiler

# 输入模板，观察：
# - AST 结构
# - 转换后的 AST
# - 生成的渲染函数代码
# - PatchFlag 标记
```

## 10.9 架构决策总结

| 决策 | 选择 | 原因 |
|------|------|------|
| 代码组织 | Monorepo | 统一版本、原子提交、共享配置 |
| 包管理器 | pnpm | 高效磁盘使用、严格依赖管理 |
| 语言 | TypeScript | 类型安全、更好的 IDE 支持 |
| 构建工具 | Rollup | 输出格式灵活、Tree-shaking 优秀 |
| 测试框架 | Vitest | 与 Vite 集成、速度快 |
| 响应式实现 | Proxy | 全面拦截、无需 hack |
| 虚拟 DOM | 是 | 跨平台、编译优化 |
| 编译器 | 自研 | 深度优化、PatchFlag、静态提升 |
| 分层架构 | 平台无关层 + 实现层 | 可扩展性、可测试性 |

## 10.10 学习资源推荐

### 官方资源

| 资源 | 地址 | 说明 |
|------|------|------|
| Vue 3 文档 | https://vuejs.org/ | 官方使用文档 |
| SFC Playground | https://play.vuejs.org/ | 在线编辑器 |
| Template Explorer | https://template-explorer.vuejs.org/ | 编译结果查看 |
| RFC 讨论 | https://github.com/vuejs/rfcs | 设计提案 |

### 调试技巧

1. 使用 **Vue DevTools** 浏览器扩展
2. 使用 `console.log` 在源码关键位置添加日志
3. 使用浏览器的 **Performance** 面板分析性能
4. 使用 **Template Explorer** 理解编译优化

## 10.11 本章小结

🎯 **核心要点**：

1. Vue 3 使用 **pnpm workspace Monorepo** 管理多个包
2. 构建系统基于 **Rollup**，输出 Global、ESM、CJS 等多种格式
3. **Feature Flags** 允许在构建时开关特性，实现 tree-shaking
4. **Vitest** 提供全面的测试能力，包括单元测试和快照测试
5. 严格的代码质量保障：ESLint + Prettier + 提交约定 + Git Hooks
6. 丰富的开发工具：SFC Playground、Template Explorer、DevTools

---

## 🎉 恭喜你完成了学习！

如果你已经看到了这里，说明你已经对 Vue 3 的核心原理有了全面的理解。接下来你可以：

1. **深入源码**：选择感兴趣的模块，结合本教程对照阅读源码
2. **动手实践**：尝试修改源码，运行测试，看看变化
3. **参与贡献**：找一个感兴趣的 issue，提交你的第一个 PR
4. **分享知识**：将你的理解写成博客，帮助更多人

> 💚 感谢你的学习，Vue.js 社区欢迎你的加入！

---

← [第 9 章：Runtime DOM](./09-runtime-dom.md) | [返回目录](./README.md)

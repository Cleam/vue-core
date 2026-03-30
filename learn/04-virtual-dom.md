# 第 4 章：虚拟 DOM —— 用 JavaScript 对象描述界面

> 虚拟 DOM 是 Vue 的"中间语言"。模板编译后生成它，运行时通过它计算最小更新。

## 4.1 什么是虚拟 DOM？

### 真实 DOM 的问题

浏览器的 DOM 对象非常"重"——每个 DOM 节点包含上百个属性和方法：

```javascript
const div = document.createElement('div')
// div 对象上有: style, className, innerHTML, offsetWidth,
// addEventListener, removeChild, ... 数百个属性
```

频繁操作真实 DOM 是昂贵的。虚拟 DOM 的核心思想是：

> **用轻量的 JavaScript 对象来描述 DOM 结构，先在内存中计算出需要的变化，再一次性应用到真实 DOM 上。**

💡 **生活比喻**：装修房子时，你不会一边画图一边砸墙。你会先在图纸（虚拟 DOM）上反复修改，确认方案后再施工（操作真实 DOM）。图纸比真的墙便宜多了。

### 虚拟 DOM 工作流程

```mermaid
graph LR
    A["模板/渲染函数"] --> B["VNode 树<br/>（虚拟 DOM）"]
    B --> C["Diff 比较<br/>新旧 VNode 树"]
    C --> D["最小化 DOM 操作"]
    D --> E["真实 DOM"]

    style B fill:#42b883,color:#fff
    style C fill:#ff9,color:#333
```

## 4.2 VNode 的结构

📦 **源码位置**：`packages/runtime-core/src/vnode.ts`

### VNode 是什么？

VNode（Virtual Node）是一个普通的 JavaScript 对象，描述了一个 DOM 节点的类型、属性和子节点：

```javascript
// 真实 DOM
<div id="app" class="container">
  <h1>Hello</h1>
  <p>World</p>
</div>

// 对应的 VNode（简化版）
{
  type: 'div',
  props: { id: 'app', class: 'container' },
  children: [
    { type: 'h1', props: null, children: 'Hello' },
    { type: 'p', props: null, children: 'World' }
  ]
}
```

### 完整的 VNode 结构

```typescript
// 📦 packages/runtime-core/src/vnode.ts（简化版）

interface VNode {
  // ===== 核心标识 =====
  type: VNodeTypes           // 节点类型：字符串(标签名) | 组件 | Symbol(特殊类型)
  key: string | number | null // 列表中的唯一标识
  ref: Ref | null            // 模板引用

  // ===== 内容 =====
  props: Record<string, any> | null  // 属性（class, style, onClick 等）
  children: VNodeChildren    // 子节点：字符串 | VNode[] | 插槽对象

  // ===== DOM 绑定（挂载后才有值） =====
  el: Node | null            // 对应的真实 DOM 节点
  anchor: Node | null        // Fragment 的锚点

  // ===== 组件相关 =====
  component: ComponentInstance | null  // 组件实例

  // ===== 编译器优化标记 =====
  patchFlag: number          // 标记哪些内容是动态的
  dynamicChildren: VNode[] | null  // 动态子节点列表
  shapeFlag: number          // 节点形状标记
}
```

### VNode 的类型

```mermaid
graph TD
    VN["VNode 类型"]
    VN --> E["Element<br/>type = 'div', 'span'..."]
    VN --> C["Component<br/>type = 组件定义对象"]
    VN --> T["Text<br/>type = Symbol('Text')"]
    VN --> CM["Comment<br/>type = Symbol('Comment')"]
    VN --> F["Fragment<br/>type = Symbol('Fragment')"]
    VN --> S["Static<br/>type = Symbol('Static')"]

    style VN fill:#35495e,color:#fff
    style E fill:#42b883,color:#fff
    style C fill:#42b883,color:#fff
    style F fill:#42b883,color:#fff
```

```typescript
// 元素节点
h('div', { class: 'box' }, 'Hello')
// → { type: 'div', props: { class: 'box' }, children: 'Hello' }

// 组件节点
h(MyComponent, { msg: 'Hi' })
// → { type: MyComponent, props: { msg: 'Hi' } }

// 文本节点
createTextVNode('hello')
// → { type: Symbol('v-txt'), children: 'hello' }

// Fragment（多根节点）
h(Fragment, null, [h('p', 'A'), h('p', 'B')])
// → { type: Symbol('v-fgt'), children: [VNode, VNode] }
```

## 4.3 ShapeFlag —— 快速判断节点类型

📦 **源码位置**：`packages/shared/src/shapeFlags.ts`

Vue 使用**位运算**来高效表示和判断节点类型：

```typescript
enum ShapeFlags {
  ELEMENT               = 1,        // 0000 0001 — HTML 元素
  FUNCTIONAL_COMPONENT  = 1 << 1,   // 0000 0010 — 函数组件
  STATEFUL_COMPONENT    = 1 << 2,   // 0000 0100 — 有状态组件
  TEXT_CHILDREN         = 1 << 3,   // 0000 1000 — 子节点是文本
  ARRAY_CHILDREN        = 1 << 4,   // 0001 0000 — 子节点是数组
  SLOTS_CHILDREN        = 1 << 5,   // 0010 0000 — 子节点是插槽
  TELEPORT              = 1 << 6,   // 0100 0000 — Teleport 组件
  SUSPENSE              = 1 << 7,   // 1000 0000 — Suspense 组件
  COMPONENT             = 0b0110,   // 组件 = 函数组件 | 有状态组件
}
```

💡 **为什么用位运算？**

可以用一个数字**同时表示多种特征**，判断也只需要一次位与操作：

```javascript
// 一个有状态组件，子节点是数组
const vnode = {
  shapeFlag: ShapeFlags.STATEFUL_COMPONENT | ShapeFlags.ARRAY_CHILDREN
  // = 0000 0100 | 0001 0000 = 0001 0100
}

// 判断是否是组件：一次位与操作
if (vnode.shapeFlag & ShapeFlags.COMPONENT) { /* ... */ }  // ✅ 超快！

// 等价于（但更慢）：
if (vnode.type === 'stateful' || vnode.type === 'functional') { /* ... */ }
```

## 4.4 PatchFlag —— 编译时的"重点标记"

📦 **源码位置**：`packages/shared/src/patchFlags.ts`

PatchFlag 是 Vue 3 的**独特优化**。编译器在编译模板时分析出哪些内容是动态的，用标记告诉运行时：

```typescript
enum PatchFlags {
  TEXT          = 1,      // 动态文本
  CLASS         = 1 << 1, // 动态 class
  STYLE         = 1 << 2, // 动态 style
  PROPS         = 1 << 3, // 动态 props（非 class/style）
  FULL_PROPS    = 1 << 4, // 有动态 key 的 props
  NEED_HYDRATION= 1 << 5, // 需要 SSR hydration
  STABLE_FRAGMENT = 1 << 6, // 子节点顺序不变的 Fragment
  KEYED_FRAGMENT = 1 << 7, // 带 key 的 Fragment
  UNKEYED_FRAGMENT = 1 << 8, // 不带 key 的 Fragment
  NEED_PATCH    = 1 << 9, // 需要 patch 但不是 props
  DYNAMIC_SLOTS = 1 << 10, // 动态插槽
  HOISTED       = -1,     // 静态提升的节点
  BAIL          = -2,     // 放弃优化
}
```

### PatchFlag 如何加速更新

```html
<div>
  <span class="static">固定文本</span>
  <span :class="cls">{{ msg }}</span>
</div>
```

编译器分析后：

```javascript
// 编译结果（简化）
function render(ctx) {
  return createVNode('div', null, [
    // 静态节点 —— 没有 PatchFlag，更新时直接跳过 ✅
    createVNode('span', { class: 'static' }, '固定文本'),

    // 动态节点 —— 有 PatchFlag，只比对标记的部分
    createVNode('span', { class: ctx.cls }, ctx.msg,
      PatchFlags.TEXT | PatchFlags.CLASS  // 只有文本和 class 是动态的
    )
  ])
}
```

运行时更新时：

```mermaid
graph TD
    A["patch 开始"] --> B{"有 patchFlag?"}
    B -->|没有| C["跳过比较<br/>（静态节点）"]
    B -->|有| D{"检查标记"}
    D -->|TEXT| E["只更新 textContent"]
    D -->|CLASS| F["只更新 className"]
    D -->|STYLE| G["只更新 style"]
    D -->|PROPS| H["只比较指定的 props"]

    style C fill:#4fc08d,color:#fff
    style E fill:#ff9,color:#333
    style F fill:#ff9,color:#333
```

💡 **生活比喻**：就像期末考试，老师划了重点（PatchFlag）。复习时你只看划了重点的章节（动态内容），没划的（静态内容）直接跳过。这比把整本书复习一遍快多了。

## 4.5 Block 树 —— 跟踪动态节点

### 传统虚拟 DOM 的问题

```html
<div>                    <!-- 静态 -->
  <div>                  <!-- 静态 -->
    <div>                <!-- 静态 -->
      <span>{{ msg }}</span>  <!-- ⚡ 动态 -->
    </div>
  </div>
</div>
```

传统虚拟 DOM 需要逐层比较所有节点，即使只有最深层的 `msg` 变了。

### Block 树的解决方案

Vue 3 引入了 **Block** 的概念：每个 Block 收集其内部所有的动态节点到一个**扁平数组**中：

```javascript
// Block VNode（带 dynamicChildren）
{
  type: 'div',
  dynamicChildren: [
    // 直接列出所有动态节点，无论嵌套多深
    { type: 'span', children: msg, patchFlag: PatchFlags.TEXT }
  ]
}
```

```mermaid
graph TD
    subgraph "传统 Diff（逐层比较）"
        A1["div"] --> B1["div"] --> C1["div"] --> D1["span ⚡"]
    end

    subgraph "Block Diff（扁平比较）"
        A2["Block div"]
        A2 -.->|"dynamicChildren"| D2["span ⚡"]
    end

    style D1 fill:#f96,color:#fff
    style D2 fill:#f96,color:#fff
    style A2 fill:#42b883,color:#fff
```

### 什么时候创建新 Block？

```mermaid
graph TD
    B["Block 边界"]
    B --> R["模板根节点"]
    B --> IF["v-if 的分支"]
    B --> FOR["v-for 的每项"]
    B --> COMP["组件根节点"]
```

结构化指令（`v-if`、`v-for`）会创建新 Block，因为它们会改变子节点的结构。

## 4.6 创建 VNode 的过程

### h() 函数

📦 **源码位置**：`packages/runtime-core/src/h.ts`

`h()` 是创建 VNode 的"用户友好"API：

```javascript
import { h } from 'vue'

// 三种用法
h('div')                                    // <div></div>
h('div', { class: 'box' })                  // <div class="box"></div>
h('div', { class: 'box' }, 'Hello')         // <div class="box">Hello</div>
h('div', null, [h('span', 'A'), h('span', 'B')])  // 嵌套子节点
```

### createVNode() —— 底层 API

```typescript
// 📦 packages/runtime-core/src/vnode.ts（简化版）

export function createVNode(type, props, children, patchFlag) {
  // 1. 规范化 class 和 style
  if (props) {
    if (props.class) {
      props.class = normalizeClass(props.class)
    }
    if (props.style) {
      props.style = normalizeStyle(props.style)
    }
  }

  // 2. 确定节点的 shapeFlag
  const shapeFlag = typeof type === 'string'
    ? ShapeFlags.ELEMENT
    : typeof type === 'object'
      ? ShapeFlags.STATEFUL_COMPONENT
      : typeof type === 'function'
        ? ShapeFlags.FUNCTIONAL_COMPONENT
        : 0

  // 3. 创建 VNode 对象
  const vnode = {
    type,
    props,
    children: null,
    key: props?.key ?? null,
    ref: props?.ref ?? null,
    el: null,
    component: null,
    shapeFlag,
    patchFlag: patchFlag || 0,
    dynamicChildren: null,
  }

  // 4. 处理子节点
  normalizeChildren(vnode, children)

  // 5. 收集到当前 Block 的 dynamicChildren 中
  if (patchFlag > 0 && currentBlock) {
    currentBlock.push(vnode)
  }

  return vnode
}
```

### normalizeChildren —— 统一子节点格式

```typescript
function normalizeChildren(vnode, children) {
  if (typeof children === 'string') {
    vnode.children = children
    vnode.shapeFlag |= ShapeFlags.TEXT_CHILDREN
  } else if (Array.isArray(children)) {
    vnode.children = children
    vnode.shapeFlag |= ShapeFlags.ARRAY_CHILDREN
  } else if (typeof children === 'object') {
    vnode.children = children
    vnode.shapeFlag |= ShapeFlags.SLOTS_CHILDREN
  }
}
```

## 4.7 VNode 的生命

一个 VNode 从创建到销毁经历以下阶段：

```mermaid
stateDiagram-v2
    [*] --> 创建: createVNode()
    创建 --> 挂载: patch(null, vnode)
    挂载 --> 活跃: el 已绑定
    活跃 --> 更新: patch(oldVNode, newVNode)
    更新 --> 活跃: el 已更新
    活跃 --> 卸载: unmount(vnode)
    卸载 --> [*]

    note right of 创建
        VNode 是一个普通 JS 对象
        el = null
    end note

    note right of 挂载
        创建真实 DOM
        vnode.el = 真实 DOM 节点
    end note

    note right of 更新
        比较新旧 VNode
        最小化 DOM 更新
    end note

    note right of 卸载
        从 DOM 中移除
        清理引用
    end note
```

## 4.8 为什么 Vue 需要虚拟 DOM？

你可能会问：既然最终还是要操作真实 DOM，为什么不直接操作呢？

### 理由 1：跨平台

虚拟 DOM 让 Vue 可以渲染到不同的目标：

```mermaid
graph TD
    V["VNode 树"]
    V --> |"runtime-dom"| D["浏览器 DOM"]
    V --> |"server-renderer"| S["HTML 字符串（SSR）"]
    V --> |"runtime-test"| T["JS 对象（测试）"]
    V --> |"自定义渲染器"| C["Canvas / WebGL / 原生"]

    style V fill:#42b883,color:#fff
```

### 理由 2：批量优化

直接操作 DOM 容易导致多次重排（reflow），虚拟 DOM 可以收集所有变化后一次性更新：

```javascript
// ❌ 直接操作 DOM —— 每行都可能触发重排
el.style.width = '100px'
el.style.height = '200px'
el.className = 'new-class'
el.textContent = 'new text'

// ✅ 虚拟 DOM —— 先计算差异，再一次性应用
// 所有变化收集到 patch 中统一处理
```

### 理由 3：声明式编程

虚拟 DOM 让你只需要**描述界面该长什么样**，而不需要**手动操作 DOM 的每一步**：

```javascript
// 命令式（手动 DOM 操作）—— 描述"怎么做"
if (show) {
  const el = document.createElement('div')
  el.textContent = msg
  container.appendChild(el)
} else {
  container.removeChild(el)
}

// 声明式（虚拟 DOM）—— 描述"是什么"
return show ? h('div', msg) : null
// Vue 自动帮你处理 DOM 的创建/更新/删除
```

## 4.9 本章小结

🎯 **核心要点**：

1. **VNode** 是用 JavaScript 对象描述 DOM 的轻量数据结构
2. **ShapeFlag** 用位运算高效标记节点类型（元素/组件/文本子节点等）
3. **PatchFlag** 是编译器留给运行时的"优化提示"，标记哪些内容是动态的
4. **Block 树** 将动态节点收集到扁平数组中，避免逐层遍历
5. **createVNode()** 创建 VNode 并规范化其属性和子节点
6. 虚拟 DOM 的价值在于：跨平台、批量优化、声明式编程

下一章我们将学习渲染器如何将 VNode 渲染为真实 DOM，以及 patch 算法是如何工作的。

---

← [第 3 章：响应式进阶](./03-reactivity-advanced.md) | [第 5 章：渲染器](./05-renderer.md) →

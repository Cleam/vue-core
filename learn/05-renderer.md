# 第 5 章：渲染器 —— 从 VNode 到真实 DOM

> 渲染器（Renderer）是 Vue 的"施工队"。它拿着虚拟 DOM 这张图纸，把界面"建"出来，并在数据变化时精确地"修补"需要更新的部分。

## 5.1 渲染器的职责

📦 **源码位置**：`packages/runtime-core/src/renderer.ts`

渲染器核心只做三件事：

```mermaid
graph LR
    A["Mount（挂载）<br/>首次创建 DOM"] --> B["Patch（补丁）<br/>更新 DOM"]
    B --> C["Unmount（卸载）<br/>移除 DOM"]

    style A fill:#42b883,color:#fff
    style B fill:#ff9,color:#333
    style C fill:#f66,color:#fff
```

- **挂载**：把 VNode 变成真实 DOM，插入页面
- **更新**：比较新旧 VNode 的差异，最小化 DOM 操作
- **卸载**：从页面移除 DOM，清理资源

## 5.2 createRenderer —— 渲染器工厂

Vue 的渲染器是通过工厂函数创建的，这是实现**平台无关**的关键：

```typescript
// 📦 packages/runtime-core/src/renderer.ts（简化版）

export function createRenderer(options: RendererOptions) {
  // options 包含平台相关的 DOM 操作
  const {
    insert,           // 插入节点
    remove,           // 移除节点
    createElement,    // 创建元素
    createText,       // 创建文本节点
    setText,          // 设置文本内容
    setElementText,   // 设置元素文本
    patchProp,        // 更新属性
    parentNode,       // 获取父节点
    nextSibling,      // 获取下一个兄弟节点
  } = options

  // 返回 render 和 createApp
  return {
    render,
    createApp: createAppAPI(render)
  }
}
```

💡 **生活比喻**：`createRenderer` 就像一个"装修公司模板"。你告诉它"用什么工具"（options），它就能装修任何"房子"。浏览器的工具是 `document.createElement`、`appendChild` 等，但如果给它 Canvas 的工具，它也能用同样的流程在画布上"装修"。

```mermaid
graph TD
    CR["createRenderer(options)"]

    subgraph "浏览器"
        O1["options = {<br/>createElement: document.createElement,<br/>insert: parent.insertBefore,<br/>remove: parent.removeChild,<br/>...}"]
    end

    subgraph "测试环境"
        O2["options = {<br/>createElement: () => ({tag}),<br/>insert: (parent, child) => parent.children.push(child),<br/>...}"]
    end

    O1 --> CR
    O2 --> CR

    CR --> R1["浏览器渲染器"]
    CR --> R2["测试渲染器"]

    style CR fill:#42b883,color:#fff
```

## 5.3 patch 函数 —— 渲染器的心脏

`patch` 是渲染器最核心的函数。它根据 VNode 类型，分发到不同的处理函数：

```typescript
// 📦 packages/runtime-core/src/renderer.ts（简化版）

function patch(n1, n2, container, anchor) {
  // n1: 旧 VNode（null 表示挂载）
  // n2: 新 VNode
  // container: 父 DOM 元素
  // anchor: 插入锚点

  // 1. 如果新旧完全相同，跳过
  if (n1 === n2) return

  // 2. 如果类型不同，卸载旧的
  if (n1 && !isSameVNodeType(n1, n2)) {
    unmount(n1)
    n1 = null  // 当作首次挂载
  }

  // 3. 根据类型分发
  const { type, shapeFlag } = n2
  switch (type) {
    case Text:
      processText(n1, n2, container, anchor)
      break
    case Comment:
      processCommentNode(n1, n2, container, anchor)
      break
    case Fragment:
      processFragment(n1, n2, container, anchor)
      break
    default:
      if (shapeFlag & ShapeFlags.ELEMENT) {
        processElement(n1, n2, container, anchor)
      } else if (shapeFlag & ShapeFlags.COMPONENT) {
        processComponent(n1, n2, container, anchor)
      }
  }
}

// 判断两个 VNode 是否是"同类型"
function isSameVNodeType(n1, n2) {
  return n1.type === n2.type && n1.key === n2.key
}
```

```mermaid
graph TD
    P["patch(n1, n2)"]
    P --> Q{"n1 === n2?"}
    Q -->|是| Skip["跳过"]
    Q -->|否| R{"类型相同?"}
    R -->|否| U["卸载 n1<br/>挂载 n2"]
    R -->|是| S{"n2.type?"}
    S -->|Text| PT["processText"]
    S -->|Comment| PC["processComment"]
    S -->|Fragment| PF["processFragment"]
    S -->|Element| PE["processElement"]
    S -->|Component| PCo["processComponent"]

    style P fill:#42b883,color:#fff
```

## 5.4 元素的挂载与更新

### 挂载元素（mountElement）

```typescript
function mountElement(vnode, container, anchor) {
  // 1. 创建 DOM 元素
  const el = (vnode.el = createElement(vnode.type))

  // 2. 处理子节点
  if (typeof vnode.children === 'string') {
    // 文本子节点
    setElementText(el, vnode.children)
  } else if (Array.isArray(vnode.children)) {
    // 子元素数组
    mountChildren(vnode.children, el)
  }

  // 3. 设置属性
  if (vnode.props) {
    for (const key in vnode.props) {
      patchProp(el, key, null, vnode.props[key])
    }
  }

  // 4. 插入到 DOM
  insert(el, container, anchor)
}
```

💡 **生活比喻**：挂载就像组装宜家家具：
1. 打开箱子（创建元素）
2. 装好内部零件（子节点）
3. 贴上标签和配件（属性）
4. 放到房间里（插入 DOM）

### 更新元素（patchElement）

```typescript
function patchElement(n1, n2) {
  const el = (n2.el = n1.el)  // 复用已有的 DOM 元素

  const oldProps = n1.props || {}
  const newProps = n2.props || {}

  // 1. 利用 PatchFlag 优化属性更新
  const patchFlag = n2.patchFlag
  if (patchFlag > 0) {
    // 编译器告诉我们哪些属性变了
    if (patchFlag & PatchFlags.CLASS) {
      // 只更新 class
      if (oldProps.class !== newProps.class) {
        patchProp(el, 'class', null, newProps.class)
      }
    }
    if (patchFlag & PatchFlags.TEXT) {
      // 只更新文本
      if (n1.children !== n2.children) {
        setElementText(el, n2.children)
      }
    }
    // ... 其他 flag
  } else {
    // 没有 PatchFlag，全量比对属性
    patchProps(el, oldProps, newProps)
  }

  // 2. 更新子节点
  patchChildren(n1, n2, el)
}
```

## 5.5 子节点的 Diff 算法

子节点更新是渲染器最复杂的部分。Vue 需要处理以下情况：

```mermaid
graph TD
    PC["patchChildren"]
    PC --> A["文本 → 文本<br/>直接替换文本"]
    PC --> B["文本 → 数组<br/>清空文本，挂载数组"]
    PC --> C["数组 → 文本<br/>卸载所有子节点，设置文本"]
    PC --> D["数组 → 数组<br/>⚡ 需要 Diff 算法"]
    PC --> E["任意 → 空<br/>卸载旧的"]
    PC --> F["空 → 任意<br/>挂载新的"]

    style D fill:#f96,color:#fff
```

### 核心：keyed Diff 算法

当新旧子节点都是数组时，Vue 使用一个高效的 Diff 算法：

```
旧: [a, b, c, d, e, f, g]
新: [a, b, d, c, h, f, g]
```

算法分为五步：

#### 第一步：从头部开始同步

```
旧: [a, b, c, d, e, f, g]
新: [a, b, d, c, h, f, g]
     ^  ^
     ✅ ✅  a 和 b 类型相同，直接 patch
```

#### 第二步：从尾部开始同步

```
旧: [a, b, c, d, e, f, g]
新: [a, b, d, c, h, f, g]
                       ^  ^
                       ✅ ✅  f 和 g 类型相同，直接 patch
```

#### 第三步：处理新增节点

```
旧: [a, b, c]
新: [a, b, c, d, e]
               ^ ^  这些是新增的，挂载它们
```

#### 第四步：处理删除节点

```
旧: [a, b, c, d, e]
新: [a, b, c]
               ^ ^  这些是多余的，卸载它们
```

#### 第五步：处理中间乱序部分

这是最复杂的情况。头尾同步后，中间部分需要特殊处理：

```
旧: [a, b, | c, d, e, | f, g]
新: [a, b, | d, c, h, | f, g]
            ^^^^^^^^^
            这部分需要：移动 + 新增 + 删除
```

```mermaid
graph TD
    A["1. 建立新节点的 key→index Map"]
    A --> B["2. 遍历旧节点"]
    B --> C{"在 Map 中找到?"}
    C -->|是| D["patch 更新<br/>记录位置映射"]
    C -->|否| E["unmount 卸载"]
    D --> F["3. 计算最长递增子序列"]
    F --> G["4. 移动/插入节点"]

    style F fill:#ff9,color:#333
```

### 最长递增子序列（LIS）

💡 **为什么需要 LIS？**

找到那些**不需要移动**的节点，只移动其他的。移动尽可能少的节点。

```
新节点在旧列表中的位置: [2, 1, NEW]
                        d→2  c→1  h→新增

最长递增子序列: [1]  (只有 c 的位置是递增的)
不在 LIS 中的需要移动: d 需要移动

操作:
1. d 移动到 c 前面
2. h 是新的，插入
3. e 在新列表中不存在，删除
```

```typescript
// 📦 packages/runtime-core/src/renderer.ts（简化版 keyed diff）

function patchKeyedChildren(c1, c2, container) {
  let i = 0
  const l2 = c2.length
  let e1 = c1.length - 1
  let e2 = l2 - 1

  // 步骤 1：从头同步
  while (i <= e1 && i <= e2) {
    if (isSameVNodeType(c1[i], c2[i])) {
      patch(c1[i], c2[i], container)
    } else break
    i++
  }

  // 步骤 2：从尾同步
  while (i <= e1 && i <= e2) {
    if (isSameVNodeType(c1[e1], c2[e2])) {
      patch(c1[e1], c2[e2], container)
    } else break
    e1--
    e2--
  }

  // 步骤 3：纯新增
  if (i > e1 && i <= e2) {
    while (i <= e2) {
      patch(null, c2[i], container)
      i++
    }
  }
  // 步骤 4：纯删除
  else if (i > e2 && i <= e1) {
    while (i <= e1) {
      unmount(c1[i])
      i++
    }
  }
  // 步骤 5：乱序部分
  else {
    // 建 map → 遍历旧节点 → 计算 LIS → 移动/插入
  }
}
```

## 5.6 key 的重要性

### 没有 key 时

```javascript
// 旧列表
<li>Apple</li>
<li>Banana</li>
<li>Cherry</li>

// 新列表（在头部插入 Date）
<li>Date</li>
<li>Apple</li>
<li>Banana</li>
<li>Cherry</li>
```

没有 key，Vue 只能按索引比较：

```
旧[0] 'Apple'  → 新[0] 'Date'    ← 更新文本
旧[1] 'Banana' → 新[1] 'Apple'   ← 更新文本
旧[2] 'Cherry' → 新[2] 'Banana'  ← 更新文本
                  新[3] 'Cherry'  ← 新建节点

结果：更新了 3 个 + 新建了 1 个 = 4 次 DOM 操作 😢
```

### 有 key 时

```html
<li key="apple">Apple</li>
<li key="banana">Banana</li>
<li key="cherry">Cherry</li>
```

有 key，Vue 可以精确匹配：

```
旧[apple]  → 新[apple]   ← 相同，不动 ✅
旧[banana] → 新[banana]  ← 相同，不动 ✅
旧[cherry] → 新[cherry]  ← 相同，不动 ✅
               新[date]   ← 新建 1 个

结果：只新建了 1 个 = 1 次 DOM 操作 😊
```

```mermaid
graph LR
    subgraph "无 key（4 次操作）"
        A1["Apple→Date"] --> A2["Banana→Apple"] --> A3["Cherry→Banana"] --> A4["新建 Cherry"]
    end

    subgraph "有 key（1 次操作）"
        B1["新建 Date"]
    end

    style A1 fill:#f66,color:#fff
    style A2 fill:#f66,color:#fff
    style A3 fill:#f66,color:#fff
    style A4 fill:#f66,color:#fff
    style B1 fill:#4fc08d,color:#fff
```

## 5.7 组件的 patch 过程

### 挂载组件

```typescript
function mountComponent(vnode, container) {
  // 1. 创建组件实例
  const instance = createComponentInstance(vnode)
  vnode.component = instance

  // 2. 初始化组件（执行 setup、应用 Options API 等）
  setupComponent(instance)

  // 3. 设置响应式更新 Effect
  setupRenderEffect(instance, vnode, container)
}
```

### setupRenderEffect —— 连接响应式和渲染

```typescript
function setupRenderEffect(instance, vnode, container) {
  // 创建一个 Effect，包裹组件的渲染逻辑
  const effect = new ReactiveEffect(() => {
    if (!instance.isMounted) {
      // === 首次挂载 ===
      const subTree = (instance.subTree = renderComponentRoot(instance))
      patch(null, subTree, container)
      vnode.el = subTree.el
      instance.isMounted = true
    } else {
      // === 更新 ===
      const prevTree = instance.subTree
      const nextTree = (instance.subTree = renderComponentRoot(instance))
      patch(prevTree, nextTree, container)
      vnode.el = nextTree.el
    }
  })

  // 绑定到调度器，确保更新是异步批量的
  instance.update = effect.run.bind(effect)
  instance.effect = effect
  instance.update()  // 首次执行（挂载）
}
```

```mermaid
sequenceDiagram
    participant R as 响应式数据
    participant E as RenderEffect
    participant VD as 渲染函数
    participant P as patch()
    participant DOM as 真实 DOM

    Note over E: 首次挂载
    E->>VD: renderComponentRoot()
    VD->>VD: 执行 render()，期间 track 依赖
    VD-->>E: 返回 VNode 树
    E->>P: patch(null, subTree)
    P->>DOM: 创建 DOM 节点

    Note over R: 数据变化
    R->>E: 通知 Effect 重新执行
    E->>VD: renderComponentRoot()
    VD-->>E: 返回新 VNode 树
    E->>P: patch(oldTree, newTree)
    P->>DOM: 最小化更新 DOM
```

## 5.8 调度器 —— 异步批量更新

📦 **源码位置**：`packages/runtime-core/src/scheduler.ts`

组件更新不是立即执行的，而是被放入一个**异步队列**中，在当前宏任务结束后统一执行：

```javascript
const state = reactive({ count: 0 })

// 在一个同步代码块中连续修改
state.count = 1
state.count = 2
state.count = 3

// 组件不会更新 3 次！
// 调度器会将 3 次更新合并为 1 次
```

```mermaid
sequenceDiagram
    participant U as 用户代码
    participant S as 调度器
    participant Q as 更新队列
    participant C as 组件更新

    U->>S: state.count = 1
    S->>Q: 将 component.update 加入队列
    U->>S: state.count = 2
    S->>Q: 已在队列中，跳过
    U->>S: state.count = 3
    S->>Q: 已在队列中，跳过

    Note over U: 同步代码执行完毕

    Q->>C: nextTick 后，统一执行
    C->>C: 只渲染一次（count = 3）
```

```typescript
// 📦 packages/runtime-core/src/scheduler.ts（简化版）

const queue: SchedulerJob[] = []
let isFlushing = false

export function queueJob(job: SchedulerJob) {
  // 去重：同一个 job 不重复入队
  if (!queue.includes(job)) {
    queue.push(job)
    queueFlush()
  }
}

function queueFlush() {
  if (!isFlushing) {
    isFlushing = true
    // 用 Promise.then 实现异步（微任务）
    Promise.resolve().then(flushJobs)
  }
}

function flushJobs() {
  // 按组件层级排序（父组件先更新）
  queue.sort((a, b) => a.id! - b.id!)

  for (const job of queue) {
    job()  // 执行组件更新
  }

  queue.length = 0
  isFlushing = false
}
```

### nextTick 的本质

```typescript
export function nextTick(fn?) {
  return fn
    ? Promise.resolve().then(fn)
    : Promise.resolve()
}

// 使用方式：
await nextTick()
// 此时 DOM 已经更新完毕
```

## 5.9 卸载过程

```typescript
function unmount(vnode) {
  if (vnode.shapeFlag & ShapeFlags.COMPONENT) {
    unmountComponent(vnode.component)
  } else {
    // 元素节点：直接从 DOM 移除
    remove(vnode.el)
  }
}

function unmountComponent(instance) {
  // 1. 调用 beforeUnmount 钩子
  // 2. 卸载子树
  unmount(instance.subTree)
  // 3. 停止响应式 Effect
  instance.effect.stop()
  // 4. 调用 unmounted 钩子
  // 5. 标记已卸载
  instance.isUnmounted = true
}
```

## 5.10 本章小结

🎯 **核心要点**：

1. **createRenderer** 是一个工厂函数，接收平台操作实现，返回渲染器——这是跨平台的关键
2. **patch** 是渲染器的核心，根据 VNode 类型分发到不同的处理逻辑
3. **PatchFlag** 让运行时只更新真正变化的属性，跳过静态内容
4. **keyed Diff** 算法分五步处理子节点更新，利用 LIS 最小化移动操作
5. **key** 帮助 Vue 精确识别节点身份，避免不必要的 DOM 操作
6. **调度器**将多次数据修改合并为一次异步更新
7. **setupRenderEffect** 将响应式系统和渲染连接起来

---

← [第 4 章：虚拟 DOM](./04-virtual-dom.md) | [第 6 章：组件系统](./06-component-system.md) →

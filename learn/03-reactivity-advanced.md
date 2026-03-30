# 第 3 章：响应式进阶 —— 依赖收集、Effect 与 Computed

> 上一章我们知道了 Proxy 可以拦截读写操作。但拦截之后"通知谁"？"怎么通知"？本章深入依赖收集与触发的核心机制。

## 3.1 先理解问题

让我们从一个具体场景出发：

```javascript
const state = reactive({ price: 10, quantity: 2 })

// 我们想让 total 自动更新
let total = state.price * state.quantity  // 20

state.price = 20
// 此时 total 还是 20 ❌ 怎么让它自动变成 40 呢？
```

我们需要一个机制：
1. **记住**这段代码（`price * quantity`）依赖了哪些数据
2. 当那些数据变化时，**自动重新执行**这段代码

这就是 **Effect（副作用函数）** 做的事。

## 3.2 Effect —— 响应式的"观察者"

📦 **源码位置**：`packages/reactivity/src/effect.ts`

### 什么是 Effect？

Effect 是一个"被监控的函数"。Vue 会记录它访问了哪些响应式数据，当那些数据变化时，自动重新执行它。

```javascript
import { reactive, effect } from '@vue/reactivity'

const state = reactive({ price: 10, quantity: 2 })

// effect 会立即执行一次传入的函数
effect(() => {
  // 在执行过程中，Vue 会记录：这个 effect 读了 price 和 quantity
  console.log('Total:', state.price * state.quantity)
})
// 输出: Total: 20

state.price = 20
// 自动输出: Total: 40 ✅
```

💡 **生活比喻**：Effect 就像一个"自动抄写员"。它第一次抄写的时候，会记住从哪些"资料柜"（响应式数据）里取过资料。之后任何一个资料柜更新了，它就会自动重新抄写一遍。

### Effect 的简化实现

```typescript
// 📦 packages/reactivity/src/effect.ts（简化版）

// 当前正在执行的 Effect（全局变量）
let activeSub: ReactiveEffect | undefined

class ReactiveEffect {
  deps: Link[] = []      // 我依赖了哪些 Dep
  fn: () => any          // 要执行的函数

  constructor(fn) {
    this.fn = fn
  }

  run() {
    const prevSub = activeSub
    activeSub = this      // 🔑 把自己设为"当前活跃的 Effect"

    try {
      return this.fn()    // 执行函数，期间的 track() 都会关联到 this
    } finally {
      activeSub = prevSub // 恢复之前的 Effect
    }
  }
}

export function effect(fn) {
  const e = new ReactiveEffect(fn)
  e.run()  // 立即执行一次
  return e
}
```

## 3.3 Dep（依赖）与 Link（链接）

📦 **源码位置**：`packages/reactivity/src/dep.ts`

### 三个核心角色

想象一个"订阅报纸"的场景：

```mermaid
graph LR
    subgraph "报社（Dep）"
        D1["state.price 的 Dep"]
        D2["state.quantity 的 Dep"]
    end

    subgraph "读者（Effect）"
        E1["Effect: 计算 total"]
        E2["Effect: 显示 price"]
    end

    subgraph "订阅单（Link）"
        L1["Link"]
        L2["Link"]
        L3["Link"]
    end

    D1 --- L1 --- E1
    D1 --- L3 --- E2
    D2 --- L2 --- E1

    style D1 fill:#f96,color:#fff
    style D2 fill:#f96,color:#fff
    style E1 fill:#69b,color:#fff
    style E2 fill:#69b,color:#fff
```

- **Dep（依赖）**：每个响应式属性（如 `state.price`）都有一个 Dep，相当于"报社"
- **Effect（副作用）**：使用数据的函数，相当于"读者"
- **Link（链接）**：连接 Dep 和 Effect 的"订阅关系"，相当于"订阅单"

### 全局依赖存储

```typescript
// 📦 packages/reactivity/src/dep.ts

// 全局 Map：存储所有对象的所有属性的 Dep
export const targetMap: WeakMap<object, Map<string | symbol, Dep>> = new WeakMap()

// 结构示意：
// targetMap = {
//   state对象 => {
//     'price'    => Dep { subs: [Link → Effect1, Link → Effect2] },
//     'quantity' => Dep { subs: [Link → Effect1] }
//   }
// }
```

```mermaid
graph TD
    TM["targetMap (WeakMap)"]
    TM --> |"state 对象"| DM["depsMap (Map)"]
    DM --> |"'price'"| D1["Dep"]
    DM --> |"'quantity'"| D2["Dep"]
    D1 --> L1["Link → Effect1"]
    D1 --> L2["Link → Effect2"]
    D2 --> L3["Link → Effect1"]

    style TM fill:#e8e,color:#333
    style D1 fill:#f96,color:#fff
    style D2 fill:#f96,color:#fff
```

### Link 的双向链表结构

Link 是 Vue 3.5 引入的优化，使用**双向链表**替代了之前的 Set 结构：

```typescript
// 📦 packages/reactivity/src/dep.ts（简化版）

class Link {
  sub: Subscriber          // 指向订阅者（Effect）
  dep: Dep                 // 指向依赖（Dep）
  version: number          // 版本号（用于脏检查）

  // Dep 的双向链表（一个 Dep 有多个订阅者）
  nextSub?: Link
  prevSub?: Link

  // Effect 的双向链表（一个 Effect 依赖多个 Dep）
  nextDep?: Link
  prevDep?: Link
}

class Dep {
  version: number = 0      // 每次 trigger 时 +1
  subs?: Link              // 订阅者链表的尾部
  activeLink?: Link        // 当前活跃的 Link

  track() {
    if (!activeSub) return  // 没有正在执行的 Effect，不收集

    // 创建 Link，连接 Dep 和当前 Effect
    let link = new Link(activeSub, this)
    // 加入 Dep 的 subs 链表
    // 加入 Effect 的 deps 链表
  }

  trigger() {
    this.version++          // 版本号 +1
    this.notify()           // 通知所有订阅者
  }

  notify() {
    // 遍历 subs 链表，通知每个 Effect
    for (let link = this.subs; link; link = link.prevSub) {
      link.sub.notify()     // 调用 Effect 的 notify
    }
  }
}
```

💡 **为什么用链表而不是 Set？**

就像用"一根绳子串珠子"vs "把珠子放在盒子里"：
- **链表**：添加/删除是 O(1)，不需要哈希计算，内存更紧凑
- **Set**：添加/删除虽然也快，但有哈希开销，且扩容时有性能抖动

对于频繁更新的场景（Vue 的更新非常频繁），链表的稳定性能更优。

## 3.4 依赖收集（Track）全流程

当你在 Effect 中读取响应式数据时，会触发一系列操作：

```mermaid
sequenceDiagram
    participant U as 用户代码
    participant E as Effect
    participant P as Proxy (get)
    participant T as track()
    participant D as Dep

    U->>E: effect(() => state.price * 2)
    E->>E: activeSub = this
    E->>P: 读取 state.price
    P->>T: track(state, 'get', 'price')
    T->>T: 从 targetMap 获取/创建 Dep
    T->>D: dep.track()
    D->>D: 创建 Link(activeSub, dep)
    D->>D: 加入双向链表
    Note over D: 现在 Dep 知道了<br/>这个 Effect 依赖了我
```

### track 函数详解

```typescript
// 📦 packages/reactivity/src/dep.ts（简化版）

export function track(target, type, key) {
  // 1. 没有活跃的 Effect，不收集
  if (!activeSub) return

  // 2. 获取该对象的依赖 Map
  let depsMap = targetMap.get(target)
  if (!depsMap) {
    targetMap.set(target, (depsMap = new Map()))
  }

  // 3. 获取该属性的 Dep
  let dep = depsMap.get(key)
  if (!dep) {
    depsMap.set(key, (dep = new Dep()))
  }

  // 4. 建立 Dep → Effect 的连接
  dep.track()
}
```

## 3.5 触发更新（Trigger）全流程

当你修改响应式数据时：

```mermaid
sequenceDiagram
    participant U as 用户代码
    participant P as Proxy (set)
    participant TR as trigger()
    participant D as Dep
    participant B as 批处理队列
    participant E as Effect

    U->>P: state.price = 20
    P->>TR: trigger(state, 'set', 'price')
    TR->>TR: startBatch()
    TR->>D: dep.trigger()
    D->>D: version++
    D->>D: 遍历 subs 链表
    D->>B: batch(effect) 加入队列
    TR->>TR: endBatch()
    B->>E: effect.run() 重新执行
```

### trigger 函数详解

```typescript
// 📦 packages/reactivity/src/dep.ts（简化版）

export function trigger(target, type, key, newValue) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return  // 从未被追踪过

  const dep = depsMap.get(key)
  if (!dep) return      // 这个属性没有被追踪

  startBatch()          // 开始批处理
  dep.trigger()         // 通知所有订阅者
  endBatch()            // 结束批处理，统一执行
}
```

## 3.6 批处理（Batching）—— 避免重复更新

```mermaid
graph TD
    A["state.a = 1"] --> B["batch(effect1)"]
    C["state.b = 2"] --> D["batch(effect1)"]
    E["state.c = 3"] --> F["batch(effect2)"]

    B --> G["endBatch()"]
    D --> G
    F --> G

    G --> H["effect1.run() — 只执行一次!"]
    G --> I["effect2.run() — 只执行一次!"]

    style H fill:#4fc08d,color:#fff
    style I fill:#4fc08d,color:#fff
```

💡 **生活比喻**：想象你是一个快递员。如果每收到一个包裹就跑一趟，效率太低了。批处理就是"先收集一批包裹，然后一次性去送"。

```typescript
// 📦 packages/reactivity/src/effect.ts（简化版）

let batchDepth = 0                            // 批处理嵌套深度
let batchedSub: Subscriber | undefined        // 待处理的 Effect 链表

function startBatch() {
  batchDepth++  // 嵌套计数 +1
}

function endBatch() {
  if (--batchDepth > 0) return  // 还在嵌套中，不执行

  // 遍历链表，依次执行所有待处理的 Effect
  while (batchedSub) {
    let e = batchedSub
    batchedSub = undefined
    while (e) {
      const next = e.next
      e.next = undefined
      e.flags &= ~NOTIFIED
      if (e.flags & ACTIVE) {
        e.trigger()  // 执行 Effect
      }
      e = next
    }
  }
}
```

## 3.7 依赖清理 —— 条件分支的智慧

考虑这种场景：

```javascript
const showName = ref(true)
const name = ref('Vue')
const age = ref(3)

effect(() => {
  if (showName.value) {
    console.log(name.value)    // 第一次执行：依赖 showName 和 name
  } else {
    console.log(age.value)     // 第二次执行：依赖 showName 和 age
  }
})

showName.value = false  // 切换分支
// 此时 Effect 不再依赖 name，而是依赖 age
// 如果不清理旧依赖，name 变化时还会触发 Effect —— 这是浪费！
```

Vue 的解决方案是在每次 Effect 重新执行时**自动清理不再使用的依赖**：

```mermaid
graph TD
    subgraph "第一次执行"
        E1["Effect"]
        E1 --> |"Link"| D1["showName 的 Dep"]
        E1 --> |"Link"| D2["name 的 Dep"]
    end

    subgraph "showName 变为 false 后重新执行"
        E2["Effect"]
        E2 --> |"Link"| D3["showName 的 Dep"]
        E2 --> |"Link"| D4["age 的 Dep"]
        E2 -.- |"❌ 已清理"| D5["name 的 Dep"]
    end
```

```typescript
// 📦 packages/reactivity/src/effect.ts

// Effect.run() 中的清理逻辑：
run() {
  // 1. 执行前：标记所有旧依赖为"待验证"
  prepareDeps(this)    // 把所有 link.version 设为 -1

  // 2. 执行函数
  const result = this.fn()
  // 执行期间，访问到的属性会调用 dep.track()
  // track 会把 link.version 更新为 dep.version

  // 3. 执行后：清理没有被访问到的依赖
  cleanupDeps(this)    // version 还是 -1 的 Link 会被移除

  return result
}
```

## 3.8 computed() 的实现

📦 **源码位置**：`packages/reactivity/src/computed.ts`

### computed 的本质

computed 既是一个**订阅者**（Subscriber），又是一个**依赖**（Dep）：

```mermaid
graph LR
    A["state.price 的 Dep"] -->|"作为订阅者"| B["computed(price * 2)"]
    B -->|"作为依赖"| C["Effect: 渲染函数"]

    style B fill:#ff9,stroke:#333
```

💡 **生活比喻**：computed 就像一个"中间商"。它从"供应商"（上游数据）那里获取数据，加工后卖给"客户"（下游 Effect）。只有客户来要货时，它才去进货（**惰性求值**）。

### 核心特性：惰性求值 + 缓存

```javascript
const price = ref(10)

// computed 创建时不会立即计算
const expensive = computed(() => {
  console.log('计算中...')  // 只有真正访问时才会执行
  return price.value * 100
})

// 还没有人访问它，所以 "计算中..." 不会输出

console.log(expensive.value)  // "计算中..." + 1000
console.log(expensive.value)  // 1000（直接返回缓存，不重新计算）

price.value = 20              // 标记为脏（dirty），但不立即重算
console.log(expensive.value)  // "计算中..." + 2000
```

### 简化版实现

```typescript
// 📦 packages/reactivity/src/computed.ts（简化版）

class ComputedRefImpl {
  dep: Dep = new Dep()       // 作为依赖：让别人依赖我
  _value: any                // 缓存的值
  effect: ReactiveEffect     // 作为订阅者：我依赖别人
  _dirty: boolean = true     // 是否需要重新计算

  constructor(getter) {
    this.effect = new ReactiveEffect(getter, () => {
      // 上游数据变化时的回调：不立即重算，只标记为脏
      if (!this._dirty) {
        this._dirty = true
        this.dep.trigger()   // 通知下游
      }
    })
  }

  get value() {
    this.dep.track()         // 收集下游的依赖
    if (this._dirty) {
      this._value = this.effect.run()  // 重新计算
      this._dirty = false
    }
    return this._value       // 返回缓存值
  }
}
```

### computed 的版本号优化

Vue 3.5 引入了**版本号机制**，避免不必要的重计算：

```typescript
class ComputedRefImpl {
  globalVersion: number    // 记录上次检查时的全局版本号

  get value() {
    // 如果全局版本号没变，说明没有任何响应式数据变化
    if (this.globalVersion === globalVersion) {
      return this._value  // 直接返回，甚至不用检查 dirty
    }
    // ...
  }
}
```

## 3.9 watch() 的实现

📦 **源码位置**：`packages/reactivity/src/watch.ts`

### watch 本质上就是一个可调度的 Effect

```mermaid
graph TD
    A["watch(source, callback)"]
    A --> B["创建 ReactiveEffect"]
    B --> C["设置 scheduler"]
    C --> D["源数据变化时"]
    D --> E["不直接 run()"]
    E --> F["而是调用 scheduler"]
    F --> G["scheduler 调用 callback(newVal, oldVal)"]

    style A fill:#42b883,color:#fff
```

```typescript
// 📦 packages/reactivity/src/watch.ts（简化版）

export function watch(source, callback, options) {
  // 1. 规范化 source 为 getter 函数
  let getter
  if (isRef(source)) {
    getter = () => source.value
  } else if (isReactive(source)) {
    getter = () => traverse(source)  // 深度遍历，收集所有属性的依赖
  } else if (isFunction(source)) {
    getter = source
  }

  let oldValue

  // 2. 创建 Effect，设置自定义调度器
  const effect = new ReactiveEffect(getter, () => {
    // 调度器：数据变化时执行
    const newValue = effect.run()
    callback(newValue, oldValue)  // 调用用户的回调
    oldValue = newValue
  })

  // 3. 立即执行一次，收集依赖并记录旧值
  if (options?.immediate) {
    const newValue = effect.run()
    callback(newValue, undefined)
    oldValue = newValue
  } else {
    oldValue = effect.run()
  }

  // 4. 返回停止函数
  return () => effect.stop()
}
```

### watchEffect vs watch

```javascript
// watchEffect：自动收集依赖，没有旧值
watchEffect(() => {
  console.log(state.count)  // 自动追踪 state.count
})

// watch：明确指定源，有新旧值
watch(
  () => state.count,  // 明确的源
  (newVal, oldVal) => {
    console.log(`${oldVal} → ${newVal}`)
  }
)
```

## 3.10 EffectScope —— 批量管理 Effect

📦 **源码位置**：`packages/reactivity/src/effectScope.ts`

### 问题：组件销毁时如何清理所有 Effect？

一个组件可能创建了很多 effect、computed、watch，销毁时需要全部清理。手动一个一个 stop 太麻烦了。

### 解决方案：EffectScope

```javascript
const scope = effectScope()

scope.run(() => {
  const count = ref(0)
  const doubled = computed(() => count.value * 2)
  watch(count, () => console.log('count changed'))

  // 以上所有的 Effect 都被收集到 scope 中
})

// 一行代码，清理所有！
scope.stop()
```

💡 **生活比喻**：EffectScope 就像一个"部门"。部门里的所有员工（Effect）在部门解散时，一次性全部离职，不需要一个一个通知。

```mermaid
graph TD
    S["EffectScope"]
    S --> E1["ReactiveEffect 1"]
    S --> E2["ReactiveEffect 2"]
    S --> C1["ComputedRefImpl"]
    S --> W1["Watch Effect"]
    S --> CS["子 EffectScope"]
    CS --> E3["ReactiveEffect 3"]

    S -.->|"scope.stop()"| X["全部清理 ✅"]

    style S fill:#42b883,color:#fff
```

## 3.11 完整的响应式流程图

```mermaid
graph TD
    subgraph "初始化阶段"
        A["effect(() => { ... })"]
        A --> B["创建 ReactiveEffect"]
        B --> C["设为 activeSub"]
        C --> D["执行 fn()"]
    end

    subgraph "依赖收集阶段"
        D --> E["访问 state.price"]
        E --> F["Proxy get 拦截"]
        F --> G["track(state, 'price')"]
        G --> H["Dep.track()"]
        H --> I["创建 Link"]
        I --> J["Link 连接 Dep ↔ Effect"]
    end

    subgraph "触发阶段"
        K["state.price = 20"] --> L["Proxy set 拦截"]
        L --> M["trigger(state, 'price')"]
        M --> N["startBatch()"]
        N --> O["Dep.trigger()"]
        O --> P["version++"]
        P --> Q["遍历 subs 链表"]
        Q --> R["batch(effect)"]
        R --> S["endBatch()"]
        S --> T["effect.run()"]
        T --> D
    end

    style A fill:#42b883,color:#fff
    style K fill:#f66,color:#fff
```

## 3.12 本章小结

🎯 **核心要点**：

1. **Effect** 是响应式的核心驱动力，它自动追踪依赖并在数据变化时重新执行
2. **Dep** 代表一个响应式属性的依赖容器，**Link** 是连接 Dep 和 Effect 的桥梁
3. **targetMap** 是全局依赖存储：`WeakMap<对象, Map<属性名, Dep>>`
4. **track()** 在读取时收集依赖，**trigger()** 在修改时触发更新
5. **批处理**确保多次数据修改只触发一次 Effect 重新执行
6. **computed** 是懒计算的——只有被访问时才计算，且会缓存结果
7. **watch** 本质是带自定义调度器的 Effect
8. **EffectScope** 让我们可以批量管理和清理 Effect

---

← [第 2 章：响应式基础](./02-reactivity-basics.md) | [第 4 章：虚拟 DOM](./04-virtual-dom.md) →

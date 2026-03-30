# 第 2 章：响应式基础 —— ref() 与 reactive()

> 响应式是 Vue 的灵魂。数据变了，界面自动更新 —— 这就是"响应式"。本章带你理解它的底层原理。

## 2.1 什么是响应式？

💡 **生活比喻**：你在 Excel 里有一个公式 `=A1*2`，当你修改 A1 的值时，公式的结果会**自动更新**。这就是响应式。

在 Vue 中：

```javascript
const count = ref(0)      // A1 单元格
const doubled = computed(() => count.value * 2)  // 公式 =A1*2

count.value = 5           // 修改 A1
console.log(doubled.value) // 自动变成 10 ✅
```

**核心问题**：JavaScript 的普通变量不具备这种能力。你改了 `a`，`b = a * 2` 不会自动更新。Vue 是怎么做到的？

## 2.2 JavaScript 的 Proxy —— 响应式的秘密武器

答案是 **Proxy**。它是 ES6 提供的一种"拦截器"，能够拦截对象的读取和修改操作。

```javascript
// 普通对象 —— 什么都拦截不了
const obj = { name: 'Vue' }
obj.name           // 直接读取，没人知道你读了
obj.name = 'React' // 直接修改，没人知道你改了

// Proxy 代理 —— 一切操作都可以拦截
const proxy = new Proxy(obj, {
  get(target, key) {
    console.log(`有人读了 ${key}`)  // 🔍 拦截读取
    return target[key]
  },
  set(target, key, value) {
    console.log(`有人把 ${key} 改成了 ${value}`)  // 🔍 拦截修改
    target[key] = value
    return true
  }
})

proxy.name           // 控制台输出: "有人读了 name"
proxy.name = 'React' // 控制台输出: "有人把 name 改成了 React"
```

💡 **生活比喻**：Proxy 就像一个"门卫"。普通对象是没有门卫的仓库，谁进谁出没人管。加了 Proxy 之后，每次取东西（get）和放东西（set）都要经过门卫登记。

## 2.3 reactive() 的实现原理

📦 **源码位置**：`packages/reactivity/src/reactive.ts`

### 核心流程

```mermaid
graph TD
    A["reactive(obj)"] --> B{"obj 已经是<br/>响应式的？"}
    B -->|是| C["直接返回"]
    B -->|否| D["createReactiveObject()"]
    D --> E["new Proxy(obj, handlers)"]
    E --> F["缓存到 reactiveMap"]
    F --> G["返回 Proxy 对象"]

    style A fill:#42b883,color:#fff
    style G fill:#42b883,color:#fff
```

### 简化版源码

```typescript
// 📦 packages/reactivity/src/reactive.ts

// 缓存：一个原始对象只创建一个 Proxy
const reactiveMap = new WeakMap()

export function reactive(target) {
  return createReactiveObject(target, mutableHandlers, reactiveMap)
}

function createReactiveObject(target, handlers, proxyMap) {
  // 1. 只能代理对象类型
  if (typeof target !== 'object') return target

  // 2. 已经是响应式的，直接返回
  if (target.__v_isReactive) return target

  // 3. 已经为这个对象创建过 Proxy，从缓存取
  const existingProxy = proxyMap.get(target)
  if (existingProxy) return existingProxy

  // 4. 创建新的 Proxy
  const proxy = new Proxy(target, handlers)
  proxyMap.set(target, proxy)
  return proxy
}
```

### 为什么用 WeakMap 做缓存？

```javascript
const obj = { name: 'Vue' }
const proxy1 = reactive(obj)
const proxy2 = reactive(obj)

console.log(proxy1 === proxy2) // true ✅ 同一个对象只有一个 Proxy
```

💡 **WeakMap 的特点**：键是弱引用。当原始对象被垃圾回收时，对应的 Proxy 也会被自动清理，不会造成内存泄漏。

### Proxy Handler（拦截器）的工作

📦 **源码位置**：`packages/reactivity/src/baseHandlers.ts`

```typescript
// 简化版 Proxy Handler
const mutableHandlers = {
  // 拦截属性读取
  get(target, key, receiver) {
    // 特殊标记：判断是否是响应式对象
    if (key === '__v_isReactive') return true
    if (key === '__v_raw') return target

    const result = Reflect.get(target, key, receiver)

    // 🔑 核心：收集依赖（记住"谁"读了这个属性）
    track(target, 'get', key)

    // 如果值也是对象，递归做响应式（惰性转换）
    if (typeof result === 'object' && result !== null) {
      return reactive(result)
    }

    return result
  },

  // 拦截属性修改
  set(target, key, value, receiver) {
    const oldValue = target[key]
    const result = Reflect.set(target, key, value, receiver)

    // 🔑 核心：触发更新（通知所有"读过"这个属性的人）
    if (value !== oldValue) {
      trigger(target, 'set', key, value)
    }

    return result
  },

  // 拦截 delete 操作
  deleteProperty(target, key) {
    const hadKey = key in target
    const result = Reflect.deleteProperty(target, key)
    if (hadKey && result) {
      trigger(target, 'delete', key)
    }
    return result
  },

  // 拦截 'key' in obj 操作
  has(target, key) {
    track(target, 'has', key)
    return Reflect.has(target, key)
  },

  // 拦截 Object.keys(obj) 操作
  ownKeys(target) {
    track(target, 'iterate', Array.isArray(target) ? 'length' : Symbol.iterator)
    return Reflect.ownKeys(target)
  }
}
```

### track 和 trigger —— 两个核心操作

这里先简单理解它们的作用，下一章会深入分析：

```mermaid
sequenceDiagram
    participant E as Effect（副作用函数）
    participant P as Proxy
    participant T as track()
    participant TR as trigger()

    E->>P: 读取 obj.count
    P->>T: track(obj, 'get', 'count')
    Note over T: 记录：Effect 依赖了<br/>obj 的 count 属性

    E->>P: 修改 obj.count = 5
    P->>TR: trigger(obj, 'set', 'count')
    Note over TR: 通知：所有依赖 obj.count<br/>的 Effect 重新执行
    TR->>E: 重新执行 Effect
```

## 2.4 ref() 的实现原理

📦 **源码位置**：`packages/reactivity/src/ref.ts`

### 为什么需要 ref？

`reactive()` 只能代理对象。但我们经常需要让**基础类型**（数字、字符串、布尔值）也具有响应式能力：

```javascript
// ❌ 这样不行！Proxy 无法代理基础类型
const count = reactive(0)

// ✅ 用 ref 包装一下
const count = ref(0)
count.value // 通过 .value 访问
```

### 核心原理

`ref` 的实现非常巧妙 —— 它不用 Proxy，而是用一个**类（Class）的 getter/setter**：

```mermaid
graph LR
    A["ref(0)"] --> B["new RefImpl(0)"]
    B --> C["RefImpl 实例"]
    C --> D[".value getter<br/>→ track()"]
    C --> E[".value setter<br/>→ trigger()"]

    style A fill:#42b883,color:#fff
```

### 简化版源码

```typescript
// 📦 packages/reactivity/src/ref.ts

class RefImpl {
  private _value: any      // 实际存储的值
  private _rawValue: any   // 原始值（用于比较）
  public dep: Dep          // 依赖容器

  constructor(value, isShallow) {
    this._rawValue = value
    this._value = isShallow ? value : toReactive(value) // 对象会自动转为 reactive
    this.dep = new Dep()
  }

  // 读取 .value 时触发
  get value() {
    this.dep.track()       // 收集依赖
    return this._value
  }

  // 修改 .value 时触发
  set value(newValue) {
    if (hasChanged(newValue, this._rawValue)) {  // 值确实变了才触发
      this._rawValue = newValue
      this._value = toReactive(newValue)         // 新值如果是对象，也做响应式
      this.dep.trigger()   // 触发更新
    }
  }
}

export function ref(value) {
  if (isRef(value)) return value  // 已经是 ref，直接返回
  return new RefImpl(value, false)
}
```

💡 **关键理解**：ref 和 reactive 的本质区别：

| 特性 | `ref()` | `reactive()` |
|------|---------|--------------|
| 实现方式 | Class 的 getter/setter | Proxy |
| 支持类型 | 任意类型（包括基础类型） | 仅对象类型 |
| 访问方式 | `.value` | 直接访问属性 |
| 依赖数量 | 整个值一个 Dep | 每个属性一个 Dep |
| 可替换整个值 | ✅ `ref.value = newObj` | ❌ 替换整个对象会丢失响应式 |

### ref 的自动解包

在模板中使用 ref 时不需要 `.value`，这是因为 Vue 在编译时做了处理：

```html
<template>
  <!-- 不需要写 count.value，编译器帮你加了 -->
  <div>{{ count }}</div>
</template>
```

在 `reactive` 对象中嵌套 ref 也会自动解包：

```javascript
const count = ref(0)
const state = reactive({ count })

// 自动解包：不需要 state.count.value
console.log(state.count) // 0（直接拿到值，不是 RefImpl 对象）
```

这是因为 Proxy 的 `get` 拦截器中有一段逻辑：

```typescript
// baseHandlers.ts 中的 get 拦截器
get(target, key, receiver) {
  const result = Reflect.get(target, key, receiver)

  // 如果取出来的是 ref，自动解包（返回 .value）
  if (isRef(result)) {
    return result.value  // 自动 unwrap
  }

  return result
}
```

## 2.5 reactive 家族的四兄弟

除了 `reactive()` 和 `ref()`，还有几个变体：

```mermaid
graph TD
    subgraph "reactive 家族"
        A["reactive()"]
        B["shallowReactive()"]
        C["readonly()"]
        D["shallowReadonly()"]
    end

    subgraph "ref 家族"
        E["ref()"]
        F["shallowRef()"]
        G["computed()"]
        H["customRef()"]
    end

    style A fill:#42b883,color:#fff
    style E fill:#42b883,color:#fff
```

| API | 深层响应式 | 可修改 | 使用场景 |
|-----|-----------|--------|----------|
| `reactive()` | ✅ | ✅ | 通用对象状态 |
| `shallowReactive()` | ❌ 仅第一层 | ✅ | 性能优化（大对象） |
| `readonly()` | ✅ | ❌ | 保护数据不被修改 |
| `shallowReadonly()` | ❌ 仅第一层 | ❌ | 性能优化 + 保护 |
| `ref()` | ✅ | ✅ | 基础类型 + 可替换对象 |
| `shallowRef()` | ❌ | ✅ | 性能优化（大对象 ref） |

### 深层 vs 浅层的区别

```javascript
// 深层响应式 —— 默认行为
const state = reactive({
  nested: {
    deep: {
      value: 'hello'
    }
  }
})
// state.nested.deep.value 也是响应式的 ✅

// 浅层响应式
const state = shallowReactive({
  nested: {
    deep: {
      value: 'hello'
    }
  }
})
// state.nested 是响应式的 ✅
// state.nested.deep.value 不是响应式的 ❌（修改不会触发更新）
```

💡 **什么时候用 shallow？**

当你有一个非常大的对象（比如从 API 返回的数千条数据），但你只需要监听顶层属性的变化时，用 shallow 版本可以避免递归创建 Proxy，大幅提升性能。

## 2.6 集合类型的响应式

对于 `Map`、`Set`、`WeakMap`、`WeakSet`，Proxy 不能直接拦截它们的方法（比如 `map.set()`、`set.add()`），所以 Vue 做了特殊处理：

📦 **源码位置**：`packages/reactivity/src/collectionHandlers.ts`

```javascript
const map = reactive(new Map())

// Vue 拦截了 Map 的所有方法：
map.set('key', 'value')  // 触发 trigger
map.get('key')            // 触发 track
map.has('key')            // 触发 track
map.delete('key')         // 触发 trigger
map.forEach(...)          // 触发 track（遍历整个 map）
```

原理是 Vue 重写了这些集合方法，在方法内部手动调用 `track()` 和 `trigger()`：

```typescript
// 简化版
const instrumentations = {
  get(key) {
    track(this, 'get', key)            // 手动收集依赖
    return Reflect.get(this, key)
  },
  set(key, value) {
    const result = Reflect.set(this, key, value)
    trigger(this, 'set', key, value)   // 手动触发更新
    return result
  },
  // ... 类似地处理 has, delete, forEach, etc.
}
```

## 2.7 数组的响应式处理

数组也有一些特殊情况需要处理：

📦 **源码位置**：`packages/reactivity/src/arrayInstrumentations.ts`

```javascript
const arr = reactive([1, 2, 3])

// 问题1：push/pop 等方法会同时读取和修改 length
arr.push(4)
// 内部：先读 length（track），再写 length（trigger）
// 如果不特殊处理，可能导致无限循环！

// 问题2：查找方法需要在原始数组中查找
arr.includes(1)
// 如果用户传入的是原始对象，需要在原始数组中也找一下
```

Vue 的解决方案：

```typescript
// 简化版
const arrayInstrumentations = {
  // push, pop, shift, unshift, splice
  // 在执行期间暂停依赖收集，避免无限循环
  push(...args) {
    pauseTracking()         // 暂停收集依赖
    const result = Array.prototype.push.apply(this, args)
    resetTracking()         // 恢复
    return result
  },

  // includes, indexOf, lastIndexOf
  // 先在代理数组上找，找不到再在原始数组上找
  includes(value) {
    let result = Array.prototype.includes.call(this, value)
    if (!result) {
      result = Array.prototype.includes.call(toRaw(this), value)
    }
    return result
  }
}
```

## 2.8 完整的响应式创建流程

```mermaid
graph TD
    A["用户调用 reactive(obj)"] --> B{"obj 类型?"}
    B -->|基础类型| C["⚠️ 返回原值<br/>建议用 ref()"]
    B -->|普通对象/数组| D["使用 baseHandlers"]
    B -->|Map/Set| E["使用 collectionHandlers"]
    B -->|已有 Proxy| F["返回已有 Proxy"]

    D --> G["new Proxy(obj, baseHandlers)"]
    E --> H["new Proxy(obj, collectionHandlers)"]

    G --> I["缓存到 reactiveMap"]
    H --> I

    I --> J["返回 Proxy ✅"]

    subgraph "baseHandlers 拦截"
        K["get → track()"]
        L["set → trigger()"]
        M["deleteProperty → trigger()"]
        N["has → track()"]
        O["ownKeys → track()"]
    end

    style A fill:#42b883,color:#fff
    style J fill:#42b883,color:#fff
```

## 2.9 本章小结

🎯 **核心要点**：

1. **Proxy** 是响应式的基础 —— 它能拦截对象的读写操作
2. **reactive()** 用 Proxy 代理对象，每个属性有独立的依赖追踪
3. **ref()** 用 Class 的 getter/setter 实现，通过 `.value` 访问
4. 读取 → `track()`（收集依赖），修改 → `trigger()`（触发更新）
5. Vue 对数组和集合类型做了特殊处理，保证响应式的正确性
6. 深层响应式会递归转换嵌套对象（惰性的，访问时才转换）

下一章我们将深入 `track()` 和 `trigger()` 的内部实现，理解依赖收集与触发的完整机制。

---

← [第 1 章：仓库全景概览](./01-overview.md) | [第 3 章：响应式进阶](./03-reactivity-advanced.md) →

# 第 6 章：组件系统 —— Vue 应用的基本单元

> 组件是 Vue 应用的积木。本章深入组件从创建到销毁的完整生命周期，以及 Composition API 的实现原理。

## 6.1 什么是组件？

从源码角度看，组件就是一个**带有特定属性的对象**：

```javascript
// 用户定义的组件（你写的代码）
const MyComponent = {
  props: { msg: String },
  setup(props) {
    const count = ref(0)
    return { count }
  },
  template: `<div>{{ msg }} {{ count }}</div>`
}

// 或者更简单的形式（SFC 编译后）
export default {
  __name: 'MyComponent',
  props: { msg: String },
  setup(props) {
    const count = ref(0)
    return { count }
  }
  // template 被编译成 render 函数
}
```

💡 **生活比喻**：组件定义就像一张"建筑设计图"。你可以用同一张图纸建很多幢楼（组件实例），每幢楼可以有不同的颜色（props），但结构（模板）是一样的。

## 6.2 组件实例（ComponentInternalInstance）

📦 **源码位置**：`packages/runtime-core/src/component.ts`

当一个组件被使用（挂载）时，Vue 会创建一个**组件实例**来管理它的状态和行为：

```typescript
// 📦 packages/runtime-core/src/component.ts（简化版）

interface ComponentInternalInstance {
  // ===== 身份标识 =====
  uid: number                  // 全局唯一 ID
  type: Component              // 组件定义对象

  // ===== 树关系 =====
  parent: ComponentInternalInstance | null   // 父组件实例
  root: ComponentInternalInstance            // 根组件实例
  vnode: VNode                 // 自身在父组件中的 VNode
  subTree: VNode               // 渲染输出的 VNode 树

  // ===== 状态 =====
  props: Record<string, any>   // 接收的属性
  attrs: Record<string, any>   // 未声明的属性（透传）
  slots: Record<string, Function>  // 插槽
  setupState: Record<string, any>  // setup() 返回的状态
  data: Record<string, any>        // Options API 的 data

  // ===== 渲染相关 =====
  render: Function             // 渲染函数
  proxy: any                   // this 代理
  effect: ReactiveEffect       // 渲染 Effect
  update: () => void           // 触发更新的函数

  // ===== 生命状态 =====
  isMounted: boolean           // 是否已挂载
  isUnmounted: boolean         // 是否已卸载

  // ===== 生命周期钩子 =====
  bc: Function[] | null        // beforeCreate
  c: Function[] | null         // created
  bm: Function[] | null        // beforeMount
  m: Function[] | null         // mounted
  bu: Function[] | null        // beforeUpdate
  u: Function[] | null         // updated
  bum: Function[] | null       // beforeUnmount
  um: Function[] | null        // unmounted
}
```

```mermaid
graph TD
    subgraph "组件实例"
        ID["uid: 1"]
        TYPE["type: MyComponent"]
        PROPS["props: { msg: 'Hello' }"]
        STATE["setupState: { count: ref(0) }"]
        RENDER["render: () => VNode"]
        EFFECT["effect: ReactiveEffect"]
        TREE["subTree: VNode 树"]
        HOOKS["生命周期钩子"]
    end

    TYPE -.->|"来自"| DEF["组件定义对象"]
    PROPS -.->|"来自"| PARENT["父组件传入"]
    TREE -.->|"渲染结果"| DOM["真实 DOM"]

    style ID fill:#42b883,color:#fff
```

## 6.3 createApp() 与 app.mount()

📦 **源码位置**：`packages/runtime-core/src/apiCreateApp.ts`

### createApp 的流程

```javascript
// 用户代码
const app = createApp(App)
app.mount('#app')
```

```mermaid
sequenceDiagram
    participant U as 用户
    participant CA as createApp
    participant CTX as AppContext
    participant M as mount()
    participant R as render()

    U->>CA: createApp(App)
    CA->>CTX: 创建应用上下文
    Note over CTX: config, components,<br/>directives, provides
    CA-->>U: 返回 app 对象

    U->>M: app.mount('#app')
    M->>M: 规范化容器
    M->>M: createVNode(App)
    M->>R: render(vnode, container)
    R->>R: patch(null, vnode, container)
    Note over R: 走组件的挂载流程
```

### 应用上下文（AppContext）

每个 Vue 应用有一个共享的上下文：

```typescript
interface AppContext {
  config: AppConfig            // 应用配置
  components: Record<string, Component>  // 全局组件
  directives: Record<string, Directive>  // 全局指令
  provides: Record<string, any>          // 全局 provide
  mixins: ComponentOptions[]             // 全局 mixins
}
```

app 对象上的方法本质上就是操作这个上下文：

```typescript
const app = {
  // 注册全局组件
  component(name, component) {
    context.components[name] = component
    return app  // 链式调用
  },

  // 注册全局指令
  directive(name, directive) {
    context.directives[name] = directive
    return app
  },

  // 全局 provide
  provide(key, value) {
    context.provides[key] = value
    return app
  },

  // 安装插件
  use(plugin, ...options) {
    plugin.install(app, ...options)
    return app
  }
}
```

## 6.4 组件的完整生命周期

```mermaid
graph TD
    A["createComponentInstance()"]
    A --> B["setupComponent()"]

    B --> B1["initProps()"]
    B --> B2["initSlots()"]
    B --> B3["setupStatefulComponent()"]

    B3 --> C{"有 setup()?"}
    C -->|是| D["执行 setup(props, context)"]
    C -->|否| E["应用 Options API"]

    D --> D1{"返回值类型?"}
    D1 -->|函数| D2["用作 render 函数"]
    D1 -->|对象| D3["暴露为 setupState"]
    D3 --> E

    E --> F["finishComponentSetup()"]
    F --> F1["编译 template → render"]

    F --> G["setupRenderEffect()"]
    G --> G1["✅ beforeMount"]
    G1 --> G2["执行 render() → VNode 树"]
    G2 --> G3["patch(null, subTree) → 挂载 DOM"]
    G3 --> G4["✅ mounted"]

    G4 --> H{"数据变化?"}
    H -->|是| I["✅ beforeUpdate"]
    I --> I1["执行 render() → 新 VNode 树"]
    I1 --> I2["patch(旧树, 新树) → 更新 DOM"]
    I2 --> I3["✅ updated"]
    I3 --> H

    H -->|组件被移除| J["✅ beforeUnmount"]
    J --> J1["unmount(subTree)"]
    J1 --> J2["effect.stop()"]
    J2 --> J3["✅ unmounted"]

    style A fill:#42b883,color:#fff
    style G4 fill:#4fc08d,color:#fff
    style J3 fill:#f66,color:#fff
```

## 6.5 setup() 的执行过程

### setupStatefulComponent

```typescript
// 📦 packages/runtime-core/src/component.ts（简化版）

function setupStatefulComponent(instance) {
  const Component = instance.type

  // 1. 创建 this 代理（让 this.xxx 能访问 props、setupState、data 等）
  instance.proxy = new Proxy(instance.ctx, PublicInstanceProxyHandlers)

  // 2. 执行 setup()
  if (Component.setup) {
    // 创建 setup 上下文
    const setupContext = {
      attrs: instance.attrs,
      slots: instance.slots,
      emit: instance.emit,
      expose: (exposed) => { instance.exposed = exposed }
    }

    // 调用 setup
    const setupResult = Component.setup(instance.props, setupContext)

    // 3. 处理返回值
    handleSetupResult(instance, setupResult)
  }
}

function handleSetupResult(instance, setupResult) {
  if (typeof setupResult === 'function') {
    // setup 返回了渲染函数
    instance.render = setupResult
  } else if (typeof setupResult === 'object') {
    // setup 返回了状态对象
    instance.setupState = proxyRefs(setupResult)  // 自动解包 ref
  }
}
```

### 为什么要 proxyRefs？

```javascript
setup() {
  const count = ref(0)
  return { count }  // 返回包含 ref 的对象
}

// 在模板中：
{{ count }}  // 不需要写 count.value

// 这是因为 proxyRefs 包装了返回对象
// 访问 setupState.count 时自动返回 count.value
```

## 6.6 this 代理（PublicInstanceProxyHandlers）

当你在模板或 Options API 中使用 `this.xxx` 时，Vue 需要知道你要访问的是哪个数据源：

```mermaid
graph TD
    THIS["this.count"]
    THIS --> A{"setupState 里有?"}
    A -->|是| B["返回 setupState.count"]
    A -->|否| C{"data 里有?"}
    C -->|是| D["返回 data.count"]
    C -->|否| E{"props 里有?"}
    E -->|是| F["返回 props.count"]
    E -->|否| G{"ctx 里有?"}
    G -->|是| H["返回 ctx.count<br/>（inject 等）"]
    G -->|否| I["返回 undefined"]

    style THIS fill:#42b883,color:#fff
```

```typescript
// 📦 packages/runtime-core/src/componentPublicInstance.ts（简化版）

const PublicInstanceProxyHandlers = {
  get(instance, key) {
    const { setupState, data, props, ctx } = instance

    // 按优先级查找
    if (key in setupState) return setupState[key]
    if (key in data) return data[key]
    if (key in props) return props[key]

    // 内置属性
    if (key === '$el') return instance.vnode.el
    if (key === '$slots') return instance.slots
    if (key === '$props') return instance.props
    if (key === '$emit') return instance.emit

    // 全局属性（app.config.globalProperties）
    const globalProperties = instance.appContext.config.globalProperties
    if (key in globalProperties) return globalProperties[key]
  },

  set(instance, key, value) {
    const { setupState, data } = instance

    if (key in setupState) { setupState[key] = value; return true }
    if (key in data) { data[key] = value; return true }

    // props 是只读的
    if (key in instance.props) {
      console.warn('Props are readonly!')
      return false
    }

    return true
  }
}
```

## 6.7 Props 系统

### Props 的初始化与验证

```typescript
// 📦 packages/runtime-core/src/componentProps.ts（简化版）

function initProps(instance, rawProps) {
  const props = {}
  const attrs = {}
  const propsOptions = instance.type.props  // 组件声明的 props

  if (rawProps) {
    for (const key in rawProps) {
      if (key in propsOptions) {
        // 声明过的 → 放入 props
        props[key] = rawProps[key]
      } else {
        // 没声明的 → 放入 attrs（透传属性）
        attrs[key] = rawProps[key]
      }
    }
  }

  // 设置默认值
  for (const key in propsOptions) {
    if (!(key in props) && propsOptions[key].default !== undefined) {
      props[key] = propsOptions[key].default
    }
  }

  // 开发模式下验证类型
  if (__DEV__) {
    validateProps(props, propsOptions)
  }

  // props 是浅响应式的（修改会通知子组件更新）
  instance.props = shallowReactive(props)
  instance.attrs = attrs
}
```

```mermaid
graph LR
    P["父组件传入的所有属性"]
    P --> |"声明过的"| PROPS["instance.props<br/>（响应式）"]
    P --> |"未声明的"| ATTRS["instance.attrs<br/>（透传）"]

    ATTRS --> |"v-bind='$attrs'"| CHILD["子组件/子元素"]

    style PROPS fill:#42b883,color:#fff
    style ATTRS fill:#ff9,color:#333
```

## 6.8 Provide / Inject —— 依赖注入

📦 **源码位置**：`packages/runtime-core/src/apiInject.ts`

### 实现原理：原型链

```javascript
// 父组件
provide('theme', 'dark')

// 深层子组件
const theme = inject('theme')  // 'dark'
```

Vue 用**原型链**实现跨层级的数据传递：

```typescript
// provide 的实现
export function provide(key, value) {
  const instance = currentInstance
  let provides = instance.provides

  // 如果是第一次 provide，创建一个新对象
  // 以父组件的 provides 为原型
  const parentProvides = instance.parent?.provides
  if (provides === parentProvides) {
    provides = instance.provides = Object.create(parentProvides)
  }

  provides[key] = value
}

// inject 的实现
export function inject(key, defaultValue) {
  const instance = currentInstance
  const provides = instance.parent?.provides

  if (provides && key in provides) {
    return provides[key]  // 沿原型链查找
  } else if (defaultValue !== undefined) {
    return defaultValue
  }
}
```

```mermaid
graph TD
    ROOT["Root provides = { theme: 'dark' }"]
    A["组件 A provides = Object.create(Root.provides)"]
    B["组件 B provides = Object.create(A.provides)"]
    C["组件 C: inject('theme')"]

    ROOT --> A
    A --> B
    B --> C

    C -.->|"沿原型链查找"| B
    B -.->|"没找到"| A
    A -.->|"没找到"| ROOT
    ROOT -.->|"找到了！'dark'"| C

    style ROOT fill:#42b883,color:#fff
    style C fill:#ff9,color:#333
```

💡 **生活比喻**：Provide/Inject 就像公司的"福利体系"。总部（Root）定了一套福利制度，各级分公司（子组件）自动继承。分公司可以添加新福利或覆盖总部的政策，但一般来说，底层员工（深层子组件）享受的是上级统一提供的福利。

## 6.9 生命周期钩子的注册

📦 **源码位置**：`packages/runtime-core/src/apiLifecycle.ts`

### 注册原理

```typescript
// 所有生命周期钩子共用同一个工厂函数
function createHook(lifecycle) {
  return (hook, target = currentInstance) => {
    if (target) {
      // 将钩子函数添加到组件实例的对应数组中
      const hooks = target[lifecycle] || (target[lifecycle] = [])
      hooks.push(hook)
    }
  }
}

export const onBeforeMount = createHook('bm')
export const onMounted = createHook('m')
export const onBeforeUpdate = createHook('bu')
export const onUpdated = createHook('u')
export const onBeforeUnmount = createHook('bum')
export const onUnmounted = createHook('um')
```

### 为什么 onMounted 只能在 setup 中调用？

```javascript
setup() {
  // ✅ 可以——此时 currentInstance 指向当前组件
  onMounted(() => {
    console.log('mounted!')
  })

  // ❌ 不行——异步回调中 currentInstance 已经不是当前组件了
  setTimeout(() => {
    onMounted(() => {})  // 警告！无法确定关联的组件
  }, 100)
}
```

因为 `onMounted` 依赖全局变量 `currentInstance` 来知道"注册到哪个组件"。`setup()` 执行期间这个变量指向当前组件，但 `setup` 执行完后就被清空了。

```mermaid
sequenceDiagram
    participant S as setup()
    participant CI as currentInstance

    S->>CI: currentInstance = 当前组件
    Note over S: 执行 setup() 中的代码
    Note over S: onMounted 可以正常注册

    S->>CI: currentInstance = null
    Note over S: setup() 执行完毕
    Note over S: 异步回调中 onMounted 无法工作
```

## 6.10 异步组件与 Suspense

### 异步组件

```javascript
const AsyncComponent = defineAsyncComponent(() =>
  import('./HeavyComponent.vue')
)
```

它的本质是创建一个包装组件：

```typescript
export function defineAsyncComponent(source) {
  let resolvedComp = null

  return {
    __asyncLoader: source,
    setup() {
      if (resolvedComp) {
        // 已加载，直接渲染
        return () => h(resolvedComp)
      }

      return new Promise((resolve) => {
        source().then((comp) => {
          resolvedComp = comp
          resolve(() => h(comp))
        })
      })
    }
  }
}
```

### Suspense 的作用

```html
<Suspense>
  <!-- 默认插槽：有异步组件 -->
  <template #default>
    <AsyncComponent />
  </template>

  <!-- fallback 插槽：加载中显示 -->
  <template #fallback>
    <div>加载中...</div>
  </template>
</Suspense>
```

```mermaid
stateDiagram-v2
    [*] --> Pending: 异步组件开始加载
    Pending --> Resolved: 加载完成
    Pending --> Fallback: 超时未完成

    Resolved --> [*]: 显示真实内容
    Fallback --> Resolved: 加载完成
    Fallback --> [*]: 切换到真实内容
```

## 6.11 内置组件

Vue 提供了几个内置组件，它们也是用同样的组件系统实现的：

| 组件 | 作用 | 源码位置 |
|------|------|----------|
| `<KeepAlive>` | 缓存组件实例，切换时不销毁 | `runtime-core/src/components/KeepAlive.ts` |
| `<Teleport>` | 将子节点渲染到 DOM 的其他位置 | `runtime-core/src/components/Teleport.ts` |
| `<Suspense>` | 等待异步组件加载 | `runtime-core/src/components/Suspense.ts` |
| `<Transition>` | CSS 过渡动画 | `runtime-dom/src/components/Transition.ts` |
| `<TransitionGroup>` | 列表过渡动画 | `runtime-dom/src/components/TransitionGroup.ts` |

### KeepAlive 的核心思想

```mermaid
graph TD
    subgraph "普通组件切换"
        A1["显示 A"] --> B1["卸载 A（销毁状态）"]
        B1 --> C1["挂载 B"]
        C1 --> D1["卸载 B（销毁状态）"]
        D1 --> E1["重新挂载 A（重置状态）"]
    end

    subgraph "KeepAlive 组件切换"
        A2["显示 A"] --> B2["停用 A（保留状态）"]
        B2 --> C2["挂载 B"]
        C2 --> D2["停用 B（保留状态）"]
        D2 --> E2["激活 A（恢复状态）✅"]
    end

    style B1 fill:#f66,color:#fff
    style D1 fill:#f66,color:#fff
    style B2 fill:#ff9,color:#333
    style D2 fill:#ff9,color:#333
    style E2 fill:#4fc08d,color:#fff
```

## 6.12 本章小结

🎯 **核心要点**：

1. **组件定义**是一个配置对象，**组件实例**是运行时创建的管理对象
2. **createApp** 创建应用上下文，**mount** 触发首次渲染
3. **setup()** 在组件实例创建后执行，返回的对象会被 `proxyRefs` 包装以自动解包 ref
4. **this 代理**按优先级在 setupState、data、props 中查找属性
5. **Provide/Inject** 用 JavaScript 原型链实现跨层级数据传递
6. **生命周期钩子**在 setup 中注册，依赖 `currentInstance` 全局变量
7. **调度器**保证组件更新是异步批量的，避免重复渲染

---

← [第 5 章：渲染器](./05-renderer.md) | [第 7 章：编译器](./07-compiler.md) →

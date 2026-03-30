# 第 9 章：Runtime DOM —— 浏览器中的 Vue

> runtime-dom 是 Vue 与浏览器之间的"翻译层"。它实现了 runtime-core 定义的抽象接口，让 Vue 能在浏览器中工作。

## 9.1 runtime-dom 的定位

```mermaid
graph TB
    subgraph "runtime-core（平台无关）"
        RC["渲染器抽象<br/>组件系统<br/>虚拟 DOM"]
        RC -->|"需要平台实现"| I["RendererOptions 接口"]
    end

    subgraph "runtime-dom（浏览器实现）"
        NO["nodeOps<br/>DOM 节点操作"]
        PP["patchProp<br/>属性/事件处理"]
        BC["内置组件<br/>Transition"]
        BD["内置指令<br/>v-show, v-model"]
    end

    I --> NO
    I --> PP

    style RC fill:#35495e,color:#fff
    style NO fill:#42b883,color:#fff
    style PP fill:#42b883,color:#fff
```

💡 **生活比喻**：runtime-core 是"建筑设计师"，它知道"先打地基，再砌墙，再装门窗"。runtime-dom 是"施工队"，它知道具体用什么材料、什么工具来完成这些工作。

## 9.2 nodeOps —— DOM 节点操作

📦 **源码位置**：`packages/runtime-dom/src/nodeOps.ts`

这是最基础的一层，封装了浏览器的 DOM API：

```typescript
// 📦 packages/runtime-dom/src/nodeOps.ts（简化版）

export const nodeOps = {
  // 插入节点
  insert(child, parent, anchor) {
    parent.insertBefore(child, anchor || null)
  },

  // 移除节点
  remove(child) {
    const parent = child.parentNode
    if (parent) parent.removeChild(child)
  },

  // 创建元素
  createElement(tag, namespace) {
    if (namespace === 'svg') {
      return document.createElementNS('http://www.w3.org/2000/svg', tag)
    }
    if (namespace === 'mathml') {
      return document.createElementNS('http://www.w3.org/1998/Math/MathML', tag)
    }
    return document.createElement(tag)
  },

  // 创建文本节点
  createText(text) {
    return document.createTextNode(text)
  },

  // 创建注释节点
  createComment(text) {
    return document.createComment(text)
  },

  // 设置文本内容
  setText(node, text) {
    node.nodeValue = text
  },

  // 设置元素文本
  setElementText(el, text) {
    el.textContent = text
  },

  // 获取父节点
  parentNode(node) {
    return node.parentNode
  },

  // 获取下一个兄弟节点
  nextSibling(node) {
    return node.nextSibling
  },

  // 查询选择器
  querySelector(selector) {
    return document.querySelector(selector)
  }
}
```

这些函数看起来很简单，但正是因为把它们抽象出来，Vue 才能支持不同的渲染目标。

## 9.3 patchProp —— 属性更新

📦 **源码位置**：`packages/runtime-dom/src/patchProp.ts`

`patchProp` 是一个**路由函数**，根据属性名的不同，分发到不同的处理逻辑：

```typescript
// 📦 packages/runtime-dom/src/patchProp.ts（简化版）

export function patchProp(el, key, prevValue, nextValue) {
  if (key === 'class') {
    patchClass(el, nextValue)
  } else if (key === 'style') {
    patchStyle(el, prevValue, nextValue)
  } else if (isOn(key)) {
    patchEvent(el, key, prevValue, nextValue)
  } else if (shouldSetAsProp(el, key)) {
    patchDOMProp(el, key, nextValue)
  } else {
    patchAttr(el, key, nextValue)
  }
}
```

```mermaid
graph TD
    PP["patchProp(el, key, prev, next)"]
    PP --> C{"key 是什么?"}
    C -->|"'class'"| PC["patchClass<br/>el.className = value"]
    C -->|"'style'"| PS["patchStyle<br/>el.style.xxx = value"]
    C -->|"'on*'"| PE["patchEvent<br/>addEventListener"]
    C -->|"DOM 属性"| PD["patchDOMProp<br/>el[key] = value"]
    C -->|"HTML 属性"| PA["patchAttr<br/>el.setAttribute"]

    style PP fill:#42b883,color:#fff
```

### Class 更新

```typescript
function patchClass(el, value) {
  if (value == null) {
    el.removeAttribute('class')
  } else {
    // 直接设置 className 比 setAttribute 更快
    el.className = value
  }
}
```

💡 **为什么用 className 而不是 setAttribute？**

性能测试显示 `el.className = xxx` 比 `el.setAttribute('class', xxx)` 快很多。Vue 在这种细节上都做了优化。

### Style 更新

```typescript
function patchStyle(el, prev, next) {
  const style = el.style

  if (!next) {
    // 移除所有样式
    el.removeAttribute('style')
  } else {
    // 设置新样式
    for (const key in next) {
      setStyle(style, key, next[key])
    }

    // 移除旧样式中不再存在的属性
    if (prev) {
      for (const key in prev) {
        if (!(key in next)) {
          setStyle(style, key, '')
        }
      }
    }
  }
}

function setStyle(style, name, val) {
  if (name.startsWith('--')) {
    // CSS 自定义属性
    style.setProperty(name, val)
  } else {
    // 自动添加浏览器前缀
    const prefixed = autoPrefix(style, name)
    style[prefixed] = val
  }
}
```

### 事件处理

📦 **源码位置**：`packages/runtime-dom/src/modules/events.ts`

Vue 的事件处理有一个巧妙的优化——**事件缓存**：

```typescript
function patchEvent(el, rawName, prevValue, nextValue) {
  // 事件缓存：避免重复 removeEventListener + addEventListener
  const invokers = el._vei || (el._vei = {})
  const existingInvoker = invokers[rawName]

  if (nextValue && existingInvoker) {
    // 🔑 优化：只替换 invoker 的 value，不需要移除重绑事件
    existingInvoker.value = nextValue
  } else {
    const eventName = rawName.slice(2).toLowerCase()  // onClick → click

    if (nextValue) {
      // 创建 invoker 包装器
      const invoker = (invokers[rawName] = createInvoker(nextValue))
      el.addEventListener(eventName, invoker)
    } else if (existingInvoker) {
      el.removeEventListener(eventName, existingInvoker)
      invokers[rawName] = undefined
    }
  }
}

function createInvoker(initialValue) {
  const invoker = (e) => {
    invoker.value(e)  // 调用实际的处理函数
  }
  invoker.value = initialValue
  return invoker
}
```

```mermaid
graph LR
    subgraph "传统方式"
        A1["移除旧事件<br/>removeEventListener"]
        A1 --> A2["添加新事件<br/>addEventListener"]
    end

    subgraph "Vue 优化方式"
        B1["invoker.value = 新函数<br/>（一次赋值搞定）✅"]
    end

    style A1 fill:#f66,color:#fff
    style A2 fill:#f66,color:#fff
    style B1 fill:#4fc08d,color:#fff
```

💡 **为什么这样更快？**

`addEventListener` 和 `removeEventListener` 是比较昂贵的 DOM 操作。Vue 用一个 invoker 包装函数作为真正绑定到 DOM 的监听器，更新时只需要替换 invoker.value（一次对象属性赋值），完全不需要操作 DOM 事件系统。

## 9.4 内置指令

### v-show

📦 **源码位置**：`packages/runtime-dom/src/directives/vShow.ts`

```typescript
// v-show 的本质：切换 display 样式
export const vShow = {
  beforeMount(el, { value }) {
    // 保存原始 display 值
    el._vod = el.style.display === 'none' ? '' : el.style.display
    setDisplay(el, value)
  },

  updated(el, { value, oldValue }) {
    if (value !== oldValue) {
      setDisplay(el, value)
    }
  },

  beforeUnmount(el, { value }) {
    setDisplay(el, value)
  }
}

function setDisplay(el, value) {
  el.style.display = value ? el._vod : 'none'
}
```

### v-show vs v-if

```mermaid
graph LR
    subgraph "v-show"
        S1["始终在 DOM 中"]
        S1 --> S2["切换 display: none"]
        S2 --> S3["适合频繁切换"]
    end

    subgraph "v-if"
        I1["条件为 false 时<br/>不在 DOM 中"]
        I1 --> I2["创建/销毁 DOM"]
        I2 --> I3["适合不频繁切换"]
    end
```

### v-model

v-model 是一个语法糖，它根据不同的表单元素生成不同的绑定：

```mermaid
graph TD
    VM["v-model"]
    VM --> |"&lt;input type='text'&gt;"| TEXT["vModelText<br/>绑定 value + onInput"]
    VM --> |"&lt;input type='checkbox'&gt;"| CB["vModelCheckbox<br/>绑定 checked + onChange"]
    VM --> |"&lt;input type='radio'&gt;"| RADIO["vModelRadio<br/>绑定 checked + onChange"]
    VM --> |"&lt;select&gt;"| SEL["vModelSelect<br/>绑定 value + onChange"]
    VM --> |"&lt;textarea&gt;"| TA["vModelText<br/>绑定 value + onInput"]
```

```typescript
// v-model on text input（简化版）
export const vModelText = {
  created(el, { modifiers: { lazy, trim, number } }) {
    el._assign = getModelAssigner(el)
    const event = lazy ? 'change' : 'input'

    el.addEventListener(event, (e) => {
      let value = el.value
      if (trim) value = value.trim()
      if (number) value = Number(value)
      el._assign(value)
    })
  },

  mounted(el, { value }) {
    el.value = value == null ? '' : value
  },

  beforeUpdate(el, { value }) {
    // 同步最新值
    if (el.value !== value) {
      el.value = value == null ? '' : value
    }
  }
}
```

## 9.5 Transition 组件

📦 **源码位置**：`packages/runtime-dom/src/components/Transition.ts`

### 过渡原理

```mermaid
sequenceDiagram
    participant V as Vue
    participant E as DOM 元素
    participant CSS as CSS 动画

    Note over V: 元素进入
    V->>E: 添加 class: v-enter-from
    V->>E: 下一帧：移除 v-enter-from，添加 v-enter-to
    E->>CSS: CSS 过渡开始
    CSS->>E: 过渡结束
    V->>E: 移除 v-enter-to, v-enter-active

    Note over V: 元素离开
    V->>E: 添加 class: v-leave-from
    V->>E: 下一帧：移除 v-leave-from，添加 v-leave-to
    E->>CSS: CSS 过渡开始
    CSS->>E: 过渡结束
    V->>E: 从 DOM 中移除元素
```

### CSS class 生命周期

```
进入过渡:
   v-enter-from → (下一帧) → v-enter-active + v-enter-to → (过渡结束) → 清除

离开过渡:
   v-leave-from → (下一帧) → v-leave-active + v-leave-to → (过渡结束) → 移除元素
```

```css
/* 用户定义的 CSS 过渡 */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
```

```mermaid
graph LR
    subgraph "进入动画"
        EF["opacity: 0<br/>enter-from"] --> EA["transition: opacity 0.3s<br/>enter-active"] --> ET["opacity: 1<br/>enter-to"]
    end

    subgraph "离开动画"
        LF["opacity: 1<br/>leave-from"] --> LA["transition: opacity 0.3s<br/>leave-active"] --> LT["opacity: 0<br/>leave-to"]
    end

    style EF fill:#f96,color:#fff
    style ET fill:#4fc08d,color:#fff
    style LF fill:#4fc08d,color:#fff
    style LT fill:#f96,color:#fff
```

## 9.6 浏览器渲染器的创建

📦 **源码位置**：`packages/runtime-dom/src/index.ts`

```typescript
// 📦 packages/runtime-dom/src/index.ts（简化版）

import { createRenderer } from '@vue/runtime-core'
import { nodeOps } from './nodeOps'
import { patchProp } from './patchProp'

// 合并所有平台操作
const rendererOptions = {
  patchProp,
  ...nodeOps
}

// 创建浏览器渲染器（延迟创建，只创建一次）
let renderer
function ensureRenderer() {
  return renderer || (renderer = createRenderer(rendererOptions))
}

// 导出给用户使用的 API
export function createApp(...args) {
  const app = ensureRenderer().createApp(...args)

  // 增强 mount 方法：支持 CSS 选择器
  const { mount } = app
  app.mount = (containerOrSelector) => {
    // 支持字符串选择器
    const container = typeof containerOrSelector === 'string'
      ? document.querySelector(containerOrSelector)
      : containerOrSelector

    // 清空容器
    container.innerHTML = ''

    // 调用原始 mount
    mount(container)
  }

  return app
}

export function render(...args) {
  ensureRenderer().render(...args)
}
```

## 9.7 Property vs Attribute

HTML 元素有两种设置"属性"的方式，Vue 需要正确区分：

```mermaid
graph TD
    subgraph "HTML Attribute"
        A["el.setAttribute('id', 'app')"]
        B["反映在 HTML 标签上"]
        C["值始终是字符串"]
    end

    subgraph "DOM Property"
        D["el.id = 'app'"]
        E["JavaScript 对象属性"]
        F["值可以是任意类型"]
    end

    style A fill:#ff9,color:#333
    style D fill:#42b883,color:#fff
```

```typescript
// Vue 的判断逻辑
function shouldSetAsProp(el, key) {
  // 这些属性应该用 DOM Property 设置（而不是 setAttribute）
  if (key === 'innerHTML' || key === 'textContent') return true
  if (key in el) return true  // 如果是 DOM 原生属性

  // 特殊情况：form 属性必须用 setAttribute
  if (key === 'form') return false

  return false
}
```

举个例子：

```html
<!-- checked 是布尔属性 -->
<input type="checkbox" :checked="true" />

<!-- 用 setAttribute 会变成 checked="true"（字符串） -->
<!-- 用 DOM Property 才是正确的 el.checked = true（布尔值） -->
```

## 9.8 事件修饰符的实现

```html
<button @click.stop.prevent="handler">
```

编译为：

```javascript
import { withModifiers } from 'vue'

h('button', {
  onClick: withModifiers(handler, ['stop', 'prevent'])
})
```

```typescript
// withModifiers 的实现
export function withModifiers(fn, modifiers) {
  return (event, ...args) => {
    for (const modifier of modifiers) {
      if (modifier === 'stop') event.stopPropagation()
      if (modifier === 'prevent') event.preventDefault()
      if (modifier === 'self' && event.target !== event.currentTarget) return
      // ...
    }
    return fn(event, ...args)
  }
}
```

### 按键修饰符

```html
<input @keyup.enter="submit" />
```

编译为：

```javascript
import { withKeys } from 'vue'

h('input', {
  onKeyup: withKeys(submit, ['enter'])
})
```

```typescript
export function withKeys(fn, modifiers) {
  return (event) => {
    if (modifiers.some(key => key === event.key.toLowerCase())) {
      return fn(event)
    }
  }
}
```

## 9.9 完整数据流

从用户代码到屏幕显示的完整流程：

```mermaid
graph TD
    A["用户代码<br/>createApp(App).mount('#app')"]
    A --> B["runtime-dom<br/>创建渲染器"]
    B --> C["runtime-core<br/>创建组件实例"]
    C --> D["执行 setup()"]
    D --> E["reactivity<br/>建立响应式状态"]
    E --> F["执行 render()"]
    F --> G["生成 VNode 树"]
    G --> H["runtime-core<br/>patch 算法"]
    H --> I["runtime-dom<br/>nodeOps + patchProp"]
    I --> J["浏览器 DOM API"]
    J --> K["🖥️ 屏幕显示"]

    K --> L{"用户交互?"}
    L -->|"点击按钮"| M["事件处理函数"]
    M --> N["修改响应式数据"]
    N --> O["触发 Effect"]
    O --> F

    style A fill:#42b883,color:#fff
    style K fill:#4fc08d,color:#fff
```

## 9.10 本章小结

🎯 **核心要点**：

1. **runtime-dom** 实现了 runtime-core 的 `RendererOptions` 接口，是 Vue 与浏览器的桥梁
2. **nodeOps** 封装了基础 DOM 操作（createElement、insert、remove 等）
3. **patchProp** 根据属性类型（class、style、事件、DOM 属性、HTML 属性）分发处理
4. **事件缓存（invoker 模式）** 避免了频繁的 addEventListener/removeEventListener
5. **v-show** 切换 display 样式，**v-model** 根据表单元素类型绑定不同属性和事件
6. **Transition** 通过精确控制 CSS class 的添加/移除时机实现过渡动画
7. Vue 正确区分 **Property** 和 **Attribute** 来设置元素属性

---

← [第 8 章：SFC 编译](./08-compiler-sfc.md) | [第 10 章：工程化生态](./10-ecosystem.md) →

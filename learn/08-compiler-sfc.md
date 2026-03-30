# 第 8 章：SFC 编译 —— .vue 文件的魔法

> `.vue` 文件（Single File Component，单文件组件）是 Vue 开发者每天都在写的东西。本章揭秘 SFC 编译器如何将一个 `.vue` 文件变成浏览器能执行的 JavaScript。

## 8.1 SFC 是什么？

一个 `.vue` 文件包含三种代码块：

```html
<!-- MyComponent.vue -->

<template>
  <div class="greeting">
    <h1>{{ msg }}</h1>
    <button @click="count++">点击了 {{ count }} 次</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const msg = 'Hello Vue!'
const count = ref(0)
</script>

<style scoped>
.greeting {
  color: green;
}
</style>
```

浏览器不认识 `.vue` 文件，所以需要 **compiler-sfc** 来编译它。

## 8.2 编译全流程

📦 **源码位置**：`packages/compiler-sfc/src/`

```mermaid
graph TD
    VUE[".vue 文件"] --> PARSE["parse()<br/>拆分为三个块"]

    PARSE --> TB["Template Block"]
    PARSE --> SB["Script Block"]
    PARSE --> STB["Style Block"]

    TB --> CT["compileTemplate()<br/>→ 渲染函数"]
    SB --> CS["compileScript()<br/>→ 组件定义"]
    STB --> CSS["compileStyle()<br/>→ CSS"]

    CT --> OUT["最终 JavaScript 模块"]
    CS --> OUT
    CSS --> CSSOUT["CSS 文件"]

    style VUE fill:#42b883,color:#fff
    style OUT fill:#4fc08d,color:#fff
```

## 8.3 Step 1：Parse —— 拆分文件

📦 **源码位置**：`packages/compiler-sfc/src/parse.ts`

`parse()` 函数将 `.vue` 文件拆分为一个 **SFCDescriptor**：

```typescript
// 📦 packages/compiler-sfc/src/parse.ts（简化版）

export function parse(source: string): SFCParseResult {
  // 1. 用 compiler-core 的解析器解析整个文件
  //    把 <template>、<script>、<style> 当作普通 HTML 标签解析
  const ast = compiler.parse(source, { parseMode: 'sfc' })

  // 2. 遍历顶层节点，按标签名分类
  const descriptor: SFCDescriptor = {
    template: null,
    script: null,
    scriptSetup: null,
    styles: [],
    customBlocks: []
  }

  ast.children.forEach(node => {
    if (node.tag === 'template') {
      descriptor.template = createBlock(node)
    } else if (node.tag === 'script') {
      if (hasSetupAttribute(node)) {
        descriptor.scriptSetup = createBlock(node)
      } else {
        descriptor.script = createBlock(node)
      }
    } else if (node.tag === 'style') {
      descriptor.styles.push(createBlock(node))
    } else {
      descriptor.customBlocks.push(createBlock(node))
    }
  })

  return { descriptor, errors }
}
```

### SFCDescriptor 结构

```mermaid
graph TD
    D["SFCDescriptor"]
    D --> T["template: SFCTemplateBlock<br/>content: '&lt;div&gt;...&lt;/div&gt;'<br/>lang: 'html' | 'pug'"]
    D --> S["script: SFCScriptBlock<br/>content: 'export default {...}'<br/>lang: 'ts' | 'js'"]
    D --> SS["scriptSetup: SFCScriptBlock<br/>content: 'const count = ref(0)'<br/>lang: 'ts' | 'js'"]
    D --> ST["styles: SFCStyleBlock[]<br/>content: '.greeting { ... }'<br/>scoped: true/false<br/>lang: 'scss' | 'less'"]

    style D fill:#42b883,color:#fff
```

## 8.4 Step 2：compileScript —— 编译脚本

📦 **源码位置**：`packages/compiler-sfc/src/compileScript.ts`

### `<script setup>` 的魔法

`<script setup>` 是 Vue 3 的语法糖。编译器会把它转换为标准的组件定义：

```html
<!-- 你写的代码 -->
<script setup>
import { ref } from 'vue'

const props = defineProps({
  msg: String
})

const emit = defineEmits(['change'])

const count = ref(0)

function increment() {
  count.value++
  emit('change', count.value)
}
</script>
```

```javascript
// 编译后的代码
import { ref } from 'vue'

export default {
  props: {
    msg: String
  },
  emits: ['change'],
  setup(props, { emit }) {
    const count = ref(0)

    function increment() {
      count.value++
      emit('change', count.value)
    }

    return { count, increment }  // 自动 return 所有顶层绑定
  }
}
```

### 编译器宏（Compiler Macros）

以下函数在编译时被处理，运行时**不存在**：

```mermaid
graph TD
    subgraph "编译器宏"
        DP["defineProps()"] --> |"编译为"| P["组件的 props 选项"]
        DE["defineEmits()"] --> |"编译为"| E["组件的 emits 选项"]
        DM["defineModel()"] --> |"编译为"| M["props + emit 组合"]
        DS["defineSlots()"] --> |"编译为"| S["类型声明"]
        DX["defineExpose()"] --> |"编译为"| X["expose() 调用"]
        WD["withDefaults()"] --> |"编译为"| WR["带默认值的 props"]
    end

    style DP fill:#ff9,color:#333
    style DE fill:#ff9,color:#333
    style DM fill:#ff9,color:#333
```

### defineProps 的编译过程

```typescript
// 你写的（TypeScript 类型声明方式）
const props = defineProps<{
  title: string
  count?: number
}>()

// 编译器提取类型信息，生成：
export default {
  props: {
    title: { type: String, required: true },
    count: { type: Number, required: false }
  },
  setup(__props) {
    const props = __props
    // ...
  }
}
```

### defineModel 的编译过程

```typescript
// 你写的
const modelValue = defineModel<string>()

// 编译为
export default {
  props: {
    modelValue: { type: String }
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    // 创建一个双向绑定的 ref
    const modelValue = useModel(props, 'modelValue')
    return { modelValue }
  }
}
```

## 8.5 Step 3：compileTemplate —— 编译模板

📦 **源码位置**：`packages/compiler-sfc/src/compileTemplate.ts`

这一步调用 compiler-dom 来编译模板，但额外做了一些 SFC 特有的处理：

```typescript
export function compileTemplate(options: SFCTemplateCompileOptions) {
  // 1. 预处理（如果使用了 Pug 等模板语言）
  if (options.preprocessLang) {
    source = preprocess(source, options.preprocessLang)
  }

  // 2. 调用 compiler-dom 编译
  const result = compiler.compile(source, {
    // 绑定元数据：告诉编译器每个变量是 props、setup、data 还是其他
    bindingMetadata: options.bindings,
    // 开启优化
    hoistStatic: true,
    // scoped CSS 的 ID
    scopeId: options.scoped ? options.id : undefined,
  })

  // 3. 返回编译结果
  return {
    code: result.code,      // 渲染函数代码
    ast: result.ast,        // AST
    source: source,         // 原始模板
    errors: result.errors,  // 错误信息
    map: result.map,        // SourceMap
  }
}
```

### 绑定元数据（bindingMetadata）

编译器需要知道模板中使用的变量来自哪里，以生成正确的访问代码：

```typescript
// 变量来源类型
enum BindingTypes {
  SETUP_LET = 'setup-let',        // setup 中的 let 变量
  SETUP_CONST = 'setup-const',    // setup 中的 const
  SETUP_REACTIVE_CONST = 'setup-reactive-const',  // const ref/reactive
  SETUP_REF = 'setup-ref',        // const xx = ref()
  PROPS = 'props',                // props 中的属性
  DATA = 'data',                  // data 中的属性
  OPTIONS = 'options',            // computed/methods 等
}
```

```mermaid
graph LR
    subgraph "Script 分析"
        S["compileScript 分析出：<br/>count → setup-ref<br/>msg → props<br/>increment → setup-const"]
    end

    subgraph "Template 使用"
        T["{{ count }}  → _ctx.count<br/>(编译器知道需要 .value 解包)"]
    end

    S -->|"bindingMetadata"| T

    style S fill:#42b883,color:#fff
```

## 8.6 Step 4：compileStyle —— 编译样式

📦 **源码位置**：`packages/compiler-sfc/src/compileStyle.ts`

### Scoped CSS 的原理

```html
<style scoped>
.greeting { color: green; }
h1 { font-size: 24px; }
</style>
```

编译后：

```css
.greeting[data-v-7ba5bd90] { color: green; }
h1[data-v-7ba5bd90] { font-size: 24px; }
```

同时，模板中的元素会加上对应的属性：

```html
<div class="greeting" data-v-7ba5bd90>
  <h1 data-v-7ba5bd90>Hello</h1>
</div>
```

```mermaid
graph LR
    subgraph "编译前"
        CSS1[".greeting { color: green }"]
        HTML1["&lt;div class='greeting'&gt;"]
    end

    subgraph "编译后"
        CSS2[".greeting[data-v-xxx] { color: green }"]
        HTML2["&lt;div class='greeting' data-v-xxx&gt;"]
    end

    CSS1 --> CSS2
    HTML1 --> HTML2

    style CSS2 fill:#42b883,color:#fff
    style HTML2 fill:#42b883,color:#fff
```

💡 **原理**：每个组件生成一个唯一的 `data-v-xxxxxx` 属性。CSS 选择器加上这个属性选择器后，就只匹配当前组件的元素。这就是 CSS 作用域隔离。

### CSS v-bind()

```html
<script setup>
const color = ref('red')
</script>

<style>
.text {
  color: v-bind(color);
}
</style>
```

编译为：

```javascript
// 运行时通过 CSS 自定义属性实现
useCssVars({
  color: () => color.value
})
```

```css
.text {
  color: var(--7ba5bd90-color);
}
```

当 `color` 变化时，Vue 更新 CSS 自定义属性的值，样式自动更新。

### 样式预处理

compiler-sfc 支持各种 CSS 预处理器：

```html
<style lang="scss" scoped>
$primary: #42b883;

.greeting {
  color: $primary;
  h1 {
    font-size: 24px;
  }
}
</style>
```

处理流程：SCSS → CSS → Scoped CSS

## 8.7 构建工具集成

compiler-sfc 不是独立运行的，它被构建工具（Vite、Webpack）调用：

```mermaid
sequenceDiagram
    participant V as Vite / Webpack
    participant P as @vitejs/plugin-vue
    participant SFC as @vue/compiler-sfc

    V->>P: 遇到 .vue 文件
    P->>SFC: parse(source)
    SFC-->>P: SFCDescriptor

    P->>SFC: compileScript(descriptor)
    SFC-->>P: 编译后的 JS

    P->>SFC: compileTemplate(descriptor)
    SFC-->>P: 渲染函数

    P->>SFC: compileStyle(descriptor)
    SFC-->>P: CSS

    P->>V: 返回合并后的 JS + CSS
```

### 最终输出

一个 `.vue` 文件最终变成这样：

```javascript
// MyComponent.vue?type=script
import { ref } from 'vue'

const __default__ = {
  __name: 'MyComponent',
  props: { msg: String },
  setup(__props) {
    const count = ref(0)
    return { count }
  }
}

// MyComponent.vue?type=template
import { createVNode, toDisplayString, openBlock, createBlock } from 'vue'

function render(_ctx, _cache) {
  return (openBlock(), createBlock("div", { class: "greeting" }, [
    createVNode("h1", null, toDisplayString(_ctx.msg)),
    createVNode("button", {
      onClick: _cache[0] || (_cache[0] = $event => (_ctx.count++))
    }, "点击了 " + toDisplayString(_ctx.count) + " 次")
  ]))
}

__default__.render = render
__default__.__scopeId = "data-v-7ba5bd90"

export default __default__

// MyComponent.vue?type=style (单独的 CSS 请求)
// .greeting[data-v-7ba5bd90] { color: green; }
```

## 8.8 HMR（热模块替换）

开发时修改 `.vue` 文件，页面不需要刷新就能看到变化。这是怎么做到的？

```mermaid
graph TD
    A["修改 .vue 文件"] --> B{"修改了什么?"}
    B -->|template| C["只重新编译模板<br/>热替换 render 函数"]
    B -->|script| D["重新编译 script<br/>热替换组件定义"]
    B -->|style| E["只重新编译样式<br/>热替换 CSS"]

    C --> F["组件保留状态<br/>只更新视图 ✅"]
    D --> G["组件重新挂载<br/>状态重置"]
    E --> H["样式立即生效<br/>无需刷新 ✅"]

    style F fill:#4fc08d,color:#fff
    style H fill:#4fc08d,color:#fff
```

compiler-sfc 为 HMR 生成额外的代码：

```javascript
// HMR 支持代码
if (import.meta.hot) {
  __default__.__hmrId = "7ba5bd90"

  import.meta.hot.accept((newModule) => {
    if (newModule) {
      // 热替换渲染函数
      __VUE_HMR_RUNTIME__.rerender("7ba5bd90", newModule.render)
    }
  })
}
```

## 8.9 自定义块

`.vue` 文件还支持自定义块：

```html
<template>...</template>
<script>...</script>

<!-- 自定义块 -->
<i18n lang="json">
{
  "en": { "hello": "Hello!" },
  "zh": { "hello": "你好!" }
}
</i18n>

<docs>
# MyComponent
这是一个示例组件。
</docs>
```

compiler-sfc 会解析这些块并放入 `descriptor.customBlocks`，由对应的构建插件（如 `@intlify/vite-plugin-vue-i18n`）处理。

## 8.10 本章小结

🎯 **核心要点**：

1. `.vue` 文件经过 **parse → compileScript → compileTemplate → compileStyle** 四步编译
2. **parse** 将文件拆分为 template、script、style 三个块
3. **compileScript** 处理 `<script setup>` 的编译器宏（defineProps 等）
4. **compileTemplate** 调用 compiler-dom 编译模板，利用 bindingMetadata 优化访问
5. **compileStyle** 实现 scoped CSS（通过 `data-v-xxx` 属性选择器）
6. **HMR** 根据修改的块类型做精确的热替换
7. compiler-sfc 由构建工具（Vite/Webpack）调用，不直接在浏览器中运行

---

← [第 7 章：编译器](./07-compiler.md) | [第 9 章：Runtime DOM](./09-runtime-dom.md) →

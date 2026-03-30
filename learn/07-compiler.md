# 第 7 章：编译器 —— 从模板到渲染函数

> 编译器是 Vue 的"翻译官"。它把人类友好的模板语法翻译成高效的 JavaScript 渲染函数。

## 7.1 编译器做了什么？

一句话概括：**把 HTML 模板变成 JavaScript 函数**。

```
输入（模板）：
<div id="app">
  <p :class="cls">{{ msg }}</p>
  <button @click="onClick">点击</button>
</div>

              ↓ 编译器 ↓

输出（渲染函数）：
function render(_ctx) {
  return _createVNode("div", { id: "app" }, [
    _createVNode("p", { class: _ctx.cls }, _toDisplayString(_ctx.msg), 3),
    _createVNode("button", { onClick: _ctx.onClick }, "点击")
  ])
}
```

## 7.2 三阶段流水线

📦 **源码位置**：`packages/compiler-core/src/compile.ts`

编译过程分为三个清晰的阶段：

```mermaid
graph LR
    A["模板字符串"] --> |"Phase 1"| B["AST<br/>抽象语法树"]
    B --> |"Phase 2"| C["优化后的 AST<br/>+ codegenNode"]
    C --> |"Phase 3"| D["JavaScript<br/>渲染函数代码"]

    style A fill:#35495e,color:#fff
    style B fill:#42b883,color:#fff
    style C fill:#ff9,color:#333
    style D fill:#4fc08d,color:#fff
```

| 阶段 | 名称 | 输入 | 输出 | 核心函数 |
|------|------|------|------|----------|
| Phase 1 | **Parse（解析）** | 模板字符串 | AST | `baseParse()` |
| Phase 2 | **Transform（转换）** | AST | 优化后的 AST | `transform()` |
| Phase 3 | **Codegen（代码生成）** | 优化后的 AST | JS 代码字符串 | `generate()` |

💡 **生活比喻**：
- **Parse** = 把一篇中文文章逐字逐句理解，标注出主语、谓语、宾语（词法分析 + 语法分析）
- **Transform** = 在原文上做批注、删除冗余、标记重点（优化和转换）
- **Codegen** = 根据批注翻译成英文（代码生成）

## 7.3 Phase 1：Parse（解析）

📦 **源码位置**：`packages/compiler-core/src/parser.ts`

### 解析器做什么？

把模板字符串解析成一棵**抽象语法树（AST）**。

```html
<div id="app">
  <p>{{ msg }}</p>
</div>
```

```mermaid
graph TD
    ROOT["RootNode"]
    ROOT --> DIV["ElementNode<br/>tag: 'div'"]
    DIV --> ATTR["AttributeNode<br/>name: 'id', value: 'app'"]
    DIV --> P["ElementNode<br/>tag: 'p'"]
    P --> INTERP["InterpolationNode<br/>{{ msg }}"]
    INTERP --> EXP["SimpleExpressionNode<br/>content: 'msg'"]

    style ROOT fill:#35495e,color:#fff
    style DIV fill:#42b883,color:#fff
    style P fill:#42b883,color:#fff
```

### AST 节点类型

```typescript
// 📦 packages/compiler-core/src/ast.ts

enum NodeTypes {
  ROOT = 0,              // 根节点
  ELEMENT = 1,           // 元素：<div>、<MyComp>
  TEXT = 2,              // 纯文本
  COMMENT = 3,           // 注释 <!-- -->
  SIMPLE_EXPRESSION = 4, // 简单表达式：msg、count
  INTERPOLATION = 5,     // 插值：{{ msg }}
  ATTRIBUTE = 6,         // 静态属性：id="app"
  DIRECTIVE = 7,         // 指令：v-if、:class、@click

  // 转换阶段生成的节点
  IF = 9,                // v-if 条件节点
  IF_BRANCH = 10,        // if/else-if/else 分支
  FOR = 11,              // v-for 循环节点
  VNODE_CALL = 13,       // createVNode() 调用
}
```

### 指令的解析

```html
<button v-on:click.stop="handleClick">
```

解析为：

```javascript
{
  type: NodeTypes.DIRECTIVE,
  name: 'on',                        // 指令名
  arg: {                             // 参数
    type: NodeTypes.SIMPLE_EXPRESSION,
    content: 'click'
  },
  modifiers: ['stop'],               // 修饰符
  exp: {                             // 表达式
    type: NodeTypes.SIMPLE_EXPRESSION,
    content: 'handleClick'
  }
}
```

### 解析器的工作原理

解析器本质上是一个**有限状态机**，逐字符扫描模板：

```mermaid
stateDiagram-v2
    [*] --> DATA: 开始扫描
    DATA --> TAG_OPEN: 遇到 '<'
    DATA --> INTERPOLATION: 遇到 '{{'
    DATA --> TEXT: 普通字符

    TAG_OPEN --> TAG_NAME: 遇到字母
    TAG_OPEN --> TAG_CLOSE: 遇到 '/'
    TAG_NAME --> ATTR_NAME: 遇到空格
    TAG_NAME --> TAG_END: 遇到 '>'

    ATTR_NAME --> ATTR_VALUE: 遇到 '='
    ATTR_VALUE --> ATTR_NAME: 属性值结束
    ATTR_NAME --> TAG_END: 遇到 '>'

    INTERPOLATION --> DATA: 遇到 '}}'
    TEXT --> DATA: 遇到 '<' 或 '{{'
    TAG_END --> DATA: 继续扫描
    TAG_CLOSE --> DATA: 闭合标签结束
```

```typescript
// 简化版解析逻辑
function baseParse(content: string): RootNode {
  const children = parseChildren(content)
  return { type: NodeTypes.ROOT, children }
}

function parseChildren(content): TemplateChildNode[] {
  const nodes = []
  while (content) {
    if (content.startsWith('{{')) {
      nodes.push(parseInterpolation(content))
    } else if (content.startsWith('<')) {
      nodes.push(parseElement(content))
    } else {
      nodes.push(parseText(content))
    }
  }
  return nodes
}
```

## 7.4 Phase 2：Transform（转换）

📦 **源码位置**：`packages/compiler-core/src/transform.ts`

### 转换器做什么？

遍历 AST 树，应用一系列**转换插件**，进行优化和代码准备。

```mermaid
graph TD
    AST["原始 AST"]
    AST --> T1["transformIf<br/>v-if → IfNode"]
    T1 --> T2["transformFor<br/>v-for → ForNode"]
    T2 --> T3["transformExpression<br/>表达式处理"]
    T3 --> T4["transformElement<br/>创建 VNodeCall"]
    T4 --> T5["transformText<br/>合并文本节点"]
    T5 --> OAST["优化后的 AST"]

    style AST fill:#35495e,color:#fff
    style OAST fill:#42b883,color:#fff
```

### 两种转换插件

**1. NodeTransform（节点转换）——通用转换**

```typescript
type NodeTransform = (
  node: TemplateChildNode,
  context: TransformContext
) => void | (() => void)
```

特点是可以返回一个**退出回调**，在子节点处理完后执行：

```typescript
// 先处理当前节点（进入），然后处理子节点，最后执行退出回调
const transformElement: NodeTransform = (node, context) => {
  // 进入：此时子节点还没处理
  console.log('进入', node.tag)

  // 返回退出回调
  return () => {
    // 退出：子节点已处理完毕
    // 此时可以根据处理后的子节点来构建 VNodeCall
    console.log('退出', node.tag)
    node.codegenNode = createVNodeCall(...)
  }
}
```

💡 **为什么需要退出回调？**

就像你画一幅画：你需要先画好内部的零件（子节点），才能确定外部的框架（父节点的 codegenNode）该怎么画。所以 `transformElement` 在退出回调中构建 VNodeCall——此时它已经知道子节点的全部信息了。

**2. DirectiveTransform（指令转换）——处理 v-* 指令**

```typescript
type DirectiveTransform = (
  dir: DirectiveNode,
  node: ElementNode,
  context: TransformContext
) => { props: Property[] }
```

将指令转换为 VNode 的属性：

```typescript
// v-bind:class="cls" → { class: cls }
const transformBind: DirectiveTransform = (dir) => {
  return {
    props: [{ key: dir.arg, value: dir.exp }]
  }
}

// v-on:click="handler" → { onClick: handler }
const transformOn: DirectiveTransform = (dir) => {
  const eventName = 'on' + capitalize(dir.arg.content)
  return {
    props: [{ key: eventName, value: dir.exp }]
  }
}
```

### 转换的执行顺序

```typescript
// 📦 packages/compiler-core/src/compile.ts

function getBaseTransformPreset() {
  return [
    // NodeTransforms（按顺序执行，顺序重要！）
    [
      transformOnce,       // v-once（标记静态）
      transformIf,         // v-if/else-if/else（结构变换）
      transformMemo,       // v-memo（记忆化）
      transformFor,        // v-for（循环结构变换）
      transformExpression, // 表达式处理
      transformSlotOutlet, // <slot /> 处理
      transformElement,    // 构建 VNodeCall（依赖前面的转换）
      transformText,       // 合并相邻文本
    ],
    // DirectiveTransforms
    {
      on: transformOn,     // @event
      bind: transformBind, // :prop
      model: transformModel, // v-model
    }
  ]
}
```

### 重要转换：v-if

```html
<div v-if="show">是</div>
<div v-else>否</div>
```

转换前（两个独立的 ElementNode）：
```
Root
├── ElementNode(div) [v-if="show"]
└── ElementNode(div) [v-else]
```

转换后（合并成 IfNode）：
```
Root
└── IfNode
    ├── Branch 1: condition="show" → ElementNode(div)
    └── Branch 2: condition=undefined → ElementNode(div)
```

最终 codegenNode 是一个三元表达式：
```javascript
show ? createVNode("div", null, "是") : createVNode("div", null, "否")
```

### 重要转换：v-for

```html
<li v-for="item in list" :key="item.id">{{ item.name }}</li>
```

转换为 `renderList` 调用：
```javascript
renderList(list, (item) => {
  return createVNode("li", { key: item.id }, toDisplayString(item.name))
})
```

### 静态提升（Hoist Static）

```html
<div>
  <span class="static">永远不变</span>
  <span>{{ dynamic }}</span>
</div>
```

编译器会把不变的节点"提升"到渲染函数外部：

```javascript
// 静态节点被提升到模块顶层（只创建一次）
const _hoisted_1 = createVNode("span", { class: "static" }, "永远不变")

function render(_ctx) {
  return createVNode("div", null, [
    _hoisted_1,  // 直接复用，不重新创建
    createVNode("span", null, toDisplayString(_ctx.dynamic), 1 /* TEXT */)
  ])
}
```

```mermaid
graph TD
    subgraph "无静态提升"
        R1["每次 render 都创建"]
        R1 --> S1["createVNode('span', {class: 'static'}, '永远不变')"]
        R1 --> D1["createVNode('span', null, dynamic)"]
    end

    subgraph "有静态提升 ✅"
        H["模块顶层：const _hoisted = createVNode(...)"]
        R2["每次 render"]
        R2 --> H2["_hoisted（复用）"]
        R2 --> D2["createVNode('span', null, dynamic)"]
    end

    style S1 fill:#f66,color:#fff
    style H fill:#4fc08d,color:#fff
    style H2 fill:#4fc08d,color:#fff
```

## 7.5 Phase 3：Codegen（代码生成）

📦 **源码位置**：`packages/compiler-core/src/codegen.ts`

### 代码生成器做什么？

遍历优化后的 AST，把每个 codegenNode 转换为 JavaScript 代码字符串。

```typescript
// 📦 packages/compiler-core/src/codegen.ts（简化版）

function generate(ast: RootNode): CodegenResult {
  const context = createCodegenContext()

  // 1. 生成导入语句
  genFunctionPreamble(ast, context)

  // 2. 生成渲染函数
  context.push('function render(_ctx, _cache) {')
  context.push('  return ')
  genNode(ast.codegenNode, context)  // 递归生成
  context.push('}')

  return {
    code: context.code,
    map: context.map
  }
}

// 根据节点类型生成对应代码
function genNode(node, context) {
  switch (node.type) {
    case NodeTypes.ELEMENT:
    case NodeTypes.IF:
    case NodeTypes.FOR:
      genNode(node.codegenNode, context)
      break
    case NodeTypes.TEXT:
      genText(node, context)
      break
    case NodeTypes.INTERPOLATION:
      genInterpolation(node, context)
      break
    case NodeTypes.VNODE_CALL:
      genVNodeCall(node, context)
      break
    // ...
  }
}
```

### genVNodeCall —— 生成 createVNode 调用

```typescript
function genVNodeCall(node: VNodeCall, context) {
  const { tag, props, children, patchFlag } = node

  context.push('_createVNode(')
  // tag
  genNode(tag, context)
  context.push(', ')
  // props
  if (props) genNode(props, context)
  else context.push('null')
  context.push(', ')
  // children
  if (children) genNode(children, context)
  // patchFlag
  if (patchFlag) {
    context.push(', ')
    context.push(String(patchFlag))
  }
  context.push(')')
}
```

## 7.6 compiler-dom 的扩展

📦 **源码位置**：`packages/compiler-dom/src/index.ts`

compiler-dom 在 compiler-core 基础上添加了 HTML 特有的处理：

```mermaid
graph TD
    CC["compiler-core<br/>平台无关"]
    CD["compiler-dom<br/>浏览器特有"]

    CD --> |"继承"| CC

    subgraph "compiler-dom 添加的内容"
        P["HTML 解析配置<br/>void 标签、命名空间等"]
        T1["v-html 转换"]
        T2["v-text 转换"]
        T3["v-show 转换"]
        T4["v-model 增强<br/>input/select/textarea"]
        T5["事件修饰符<br/>.stop .prevent .self"]
        T6["HTML 嵌套验证"]
    end

    style CC fill:#35495e,color:#fff
    style CD fill:#42b883,color:#fff
```

### 事件修饰符处理

```html
<button @click.stop.prevent="handler">
```

编译为：

```javascript
createVNode("button", {
  onClick: withModifiers(handler, ["stop", "prevent"])
}, "按钮")
```

### v-model 对不同元素的处理

```html
<input v-model="text" />        <!-- text input -->
<input type="checkbox" v-model="checked" />  <!-- checkbox -->
<select v-model="selected">     <!-- select -->
```

每种表单元素需要不同的属性和事件：

```typescript
// text input
{ value: text, onInput: (e) => text = e.target.value }

// checkbox
{ checked: checked, onChange: (e) => checked = e.target.checked }

// select
{ value: selected, onChange: (e) => selected = e.target.value }
```

## 7.7 完整编译示例

让我们跟踪一个完整的编译过程：

### 输入模板

```html
<div>
  <h1>Hello</h1>
  <p v-if="show">{{ msg }}</p>
  <ul>
    <li v-for="item in list" :key="item.id">{{ item.name }}</li>
  </ul>
</div>
```

### Phase 1：Parse 结果

```mermaid
graph TD
    ROOT["Root"]
    ROOT --> DIV["Element: div"]
    DIV --> H1["Element: h1"]
    H1 --> T1["Text: 'Hello'"]
    DIV --> P["Element: p<br/>v-if='show'"]
    P --> INT["Interpolation: {{ msg }}"]
    DIV --> UL["Element: ul"]
    UL --> LI["Element: li<br/>v-for='item in list'<br/>:key='item.id'"]
    LI --> INT2["Interpolation: {{ item.name }}"]
```

### Phase 2：Transform 结果

```mermaid
graph TD
    ROOT["Root<br/>(helpers: createVNode, renderList, ...)"]
    ROOT --> DIV["Element: div<br/>codegenNode: VNodeCall"]
    DIV --> H1["Element: h1<br/>⬆️ 静态提升"]
    DIV --> IF["IfNode<br/>codegenNode: show ? ... : comment"]
    IF --> B1["Branch: p<br/>codegenNode: VNodeCall"]
    DIV --> UL["Element: ul<br/>codegenNode: VNodeCall"]
    UL --> FOR["ForNode<br/>codegenNode: renderList(...)"]

    style H1 fill:#4fc08d,color:#fff
    style IF fill:#ff9,color:#333
    style FOR fill:#ff9,color:#333
```

### Phase 3：Codegen 结果

```javascript
import { createVNode, toDisplayString, renderList, openBlock, createBlock, Fragment, createCommentVNode } from "vue"

const _hoisted_1 = createVNode("h1", null, "Hello")

export function render(_ctx, _cache) {
  return (openBlock(), createBlock("div", null, [
    _hoisted_1,
    _ctx.show
      ? (openBlock(), createBlock("p", { key: 0 }, toDisplayString(_ctx.msg), 1))
      : createCommentVNode("", true),
    createVNode("ul", null, [
      (openBlock(true), createBlock(Fragment, null, renderList(_ctx.list, (item) => {
        return (openBlock(), createBlock("li", { key: item.id }, toDisplayString(item.name), 1))
      }), 128))
    ])
  ]))
}
```

## 7.8 编译器与运行时的协作

```mermaid
graph LR
    subgraph "编译时（构建阶段）"
        C["编译器分析模板"]
        C --> PF["标记 PatchFlag"]
        C --> HS["静态提升"]
        C --> BT["Block 树"]
    end

    subgraph "运行时（浏览器中）"
        R["渲染器使用优化信息"]
        PF --> R
        HS --> R
        BT --> R
        R --> D["最小化 DOM 操作"]
    end

    style C fill:#fbf,stroke:#333
    style R fill:#bfb,stroke:#333
```

这种"编译时分析 + 运行时利用"的策略，是 Vue 3 性能提升的关键。React 等框架在运行时做全量 Diff，而 Vue 在编译时就已经知道哪些内容会变化，运行时只需要关注这些动态部分。

## 7.9 本章小结

🎯 **核心要点**：

1. 编译器分三个阶段：**Parse**（模板 → AST）→ **Transform**（优化 AST）→ **Codegen**（AST → JS）
2. **Parse** 是一个有限状态机，逐字符扫描模板，构建 AST
3. **Transform** 通过插件机制（NodeTransform + DirectiveTransform）处理指令和优化
4. **Codegen** 遍历 codegenNode 树生成 JavaScript 渲染函数
5. **静态提升**把不变的节点提到渲染函数外部，避免重复创建
6. **PatchFlag** 编译器给运行时的"提示"，让 patch 只关注动态部分
7. **compiler-dom** 在 compiler-core 基础上添加 HTML 特有处理

---

← [第 6 章：组件系统](./06-component-system.md) | [第 8 章：SFC 编译](./08-compiler-sfc.md) →

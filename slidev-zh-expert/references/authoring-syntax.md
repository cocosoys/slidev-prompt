# Slidev 写作与语法

## 基本文件模型

Slidev 的演示通常以一个 Slidev Markdown 作为入口，默认是 `slides.md`。也可以通过 CLI 传入别的入口文件。

核心语法骨架：

```md
---
theme: seriph
title: 你的标题
---

# 第一页

---
layout: center
---

# 第二页
```

## 幻灯片分隔与 headmatter

- 用两侧留空行的 `---` 分隔幻灯片。
- 第一段 frontmatter 同时也是整个项目的 `headmatter`，负责全局配置。
- 后续 frontmatter 负责单页配置，如 `layout`、`background`、`class`、`transition`、`clicks`。

## 演讲者备注

每页末尾的 HTML 注释块会被视为该页备注，并在演讲者模式中显示。

```md
# 结论页

这是正文。

<!--
这里写讲者备注。
可以用 Markdown。
-->
```

## 代码块能力

Slidev 的代码能力是核心卖点之一：

- 语法高亮：默认基于 Shiki。
- 行号、行高亮、动态行高亮。
- 代码组。
- Monaco 编辑器、Monaco Diff、Monaco Runner。
- TwoSlash 类型注释。
- 可导入外部代码片段。

典型用法：

````md
```ts {2-4|6|all}
function add(a: number, b: number) {
  return a + b
}

console.log(add(1, 2))
```
````

## Monaco 与 TwoSlash

- `{monaco}`：把代码块变成可编辑 Monaco。
- `{monaco-run}`：把代码块变成可运行的 Runner。
- TwoSlash 适合讲 TypeScript 类型推导、报错与补全。

适用建议：

- 讲“结果差异”时，用 Monaco Diff。
- 讲“交互式试验”时，用 Monaco Runner。
- 讲“类型系统”时，用 TwoSlash。

## LaTeX、Mermaid、PlantUML

Slidev 原生适合技术内容表达：

- LaTeX：数学与化学公式。
- Mermaid：流程图、时序图、状态图。
- PlantUML：更工程化的 UML 场景。

````md
```mermaid
sequenceDiagram
  Alice->>Bob: Hello
```
````

## MDC / Comark 语法

MDC（新版文档也提到 Comark）适合做“轻量样式化 Markdown”，尤其适合：

- 给标题、段落、列表补类名。
- 给 view-transition 命名。
- 不想频繁手写 HTML/Vue 时。

如果需求只是“让 Markdown 多一点样式语义”，优先用 MDC；如果逻辑复杂，再用组件。

## 组件与 HTML 混排

Slidev Markdown 中可以直接嵌入：

- HTML
- Vue 组件
- 内置组件
- 主题提供的组件
- addon 提供的组件

这使得“文稿 + 组件 + 样式类”可以无缝混写。

## 资源处理规则

官方 FAQ 中非常关键的一点：

- Markdown 正文里的相对路径资源会被 Vite 静态分析并改写。
- frontmatter、组件 props 等位置的相对路径通常不会被静态分析，构建后容易 404。
- 对这些位置的资源，应放进 `public/` 并使用绝对路径，如 `/bg/cover.png`。

错误示例：

```md
---
background: ./cover.png
---
```

更稳妥的写法：

```md
---
background: /cover.png
---
```

## 语法层最佳实践

- 大纲重写优先，样式后置。
- 每页只保留一个主信息点。
- 用 `headmatter` 放全局配置，用单页 frontmatter 放局部例外。
- 对技术演讲，尽量少把长代码整页堆满；优先配合行高亮、分步显示、双栏布局。
- 把备注写在页尾，而不是正文中间。
- 在资源路径上优先“能静态分析就相对路径，否则进 public”。

## 参考来源

- 官方中文文档：语法指南、FAQ、Mermaid、MDC、Monaco 编辑器、Monaco 运行器、TwoSlash  
  https://cn.sli.dev/guide/syntax  
  https://cn.sli.dev/guide/faq  
  https://cn.sli.dev/features/mermaid.html  
  https://cn.sli.dev/features/mdc  
  https://cn.sli.dev/features/monaco-editor  
  https://cn.sli.dev/features/monaco-run  
  https://cn.sli.dev/features/twoslash

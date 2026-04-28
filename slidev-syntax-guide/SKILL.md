---
name: slidev-syntax-guide
description: 用中文讲解 Slidev 扩展 Markdown 语法，包括 frontmatter、分隔页、备注、局部样式和常见写法。适用于“Slidev 语法怎么写”“我要把 Markdown 改成 Slidev 页面”“我要补备注和交互标记”等请求。
---

# Slidev 语法指南

优先把用户现有内容改成可运行的 Slidev 源码，不要只罗列语法清单。

## 何时使用本技能

- 用户给出普通 Markdown，希望改成 Slidev。
- 用户不会写 frontmatter、备注、布局语法。
- 需要解释为什么某段 Markdown 在 Slidev 中不生效。

## 分页分隔符

用空行包住 `---`：

```markdown
# 第 1 页

---

# 第 2 页
```

## Frontmatter

全局 frontmatter 放在第一页顶部：

```yaml
---
theme: default
title: 中文演示
transition: slide-left
---
```

单页 frontmatter 放在某一页前：

```markdown
---
layout: center
---

# 居中页
```

## 讲者备注

```markdown
# 重点页面

<!--
这里写讲者备注
-->
```

备注不面向观众，适合写提醒词和时间点。

## MDC 语法

Slidev 支持在 Markdown 中直接写组件：

```markdown
<Toc />
<Link to="5">跳转</Link>
```

## 列表

普通列表可直接写 Markdown。需要渐进展示时，再改为：

```markdown
<v-clicks>

- 第一点
- 第二点
- 第三点

</v-clicks>
```

## 图片

优先放在 `public/` 目录：

```markdown
![架构图](/images/architecture.png)
```

中文演示里图片通常信息密度高，必要时单独成页。

## 链接

```markdown
[项目地址](https://example.com)
```

对外部链接保持克制，正式演示中优先可离线展示内容。

## 表格

```markdown
| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| A | 简单 | 扩展弱 |
```

投屏场景下表格不要过宽，信息多时优先改成卡片或分栏。

## 引用块

```markdown
> 关键结论写在这里。
```

适合放定义、警示语、设计原则。

## 水平线

普通 Markdown 里的 `---` 在 Slidev 中常被当作分页。若只想画分隔线，优先用 HTML 或样式类，而不是裸写 `---`。

## Markdown 中嵌入 HTML

可以直接写：

```markdown
<div class="text-center text-blue-600">
  自定义内容
</div>
```

适合轻量排版，不适合写复杂逻辑。

## 转义

需要显示反引号、花括号等特殊字符时，优先用代码块或行内代码包住。

## 插槽语法

布局常用 `::right::` 之类的插槽：

```markdown
---
layout: two-cols
---

# 左边

::right::

# 右边
```

## 全局层

需要所有页面共享元素时，可通过主题、布局、全局组件处理，不建议每页重复粘贴页脚和 Logo。

## 局部样式

```markdown
<style scoped>
h1 {
  color: #2563eb;
}
</style>
```

局部样式只在当前页生效，适合临时修正。

## 特殊字符

中文排版里注意全角标点、数学符号、箭头符号在不同字体下的显示效果。导出前要实测。

## 最佳实践

- 先保证语法正确，再谈视觉复杂度。
- 一页只承载一个主要结论。
- 图、表、代码不要同时塞满一页。
- 中文演示优先压缩句子而不是压缩字号。

## 常见语法错误

- 分页符前后没有空行。
- frontmatter 缩进错误。
- 布局插槽位置写错。
- 备注写成正文。
- HTML 与 Markdown 混写时标签未闭合。

## 输出格式

输出时优先给：

- 可直接运行的 Slidev 语法。
- 必要的最小示例。
- 用户原内容中哪些部分需要改写为备注、布局或组件。

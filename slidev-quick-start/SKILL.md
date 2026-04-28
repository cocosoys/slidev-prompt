---
name: slidev-quick-start
description: 用中文快速创建 Slidev 演示项目，生成 slides.md、package.json 脚本和基础目录，并处理中国用户常见的中文字体、Windows 路径、依赖下载与本地预览问题。适用于“帮我新建 Slidev 项目”“把内容整理成 Slidev 幻灯片”“快速搭一个技术分享 deck”等请求。
---

# Slidev 快速开始

在明确要用 Slidev 后，优先直接产出一个能运行、能预览、能继续扩写的最小项目。

## 何时使用本技能

- 从零创建 Slidev 演示项目。
- 把现有提纲、讲稿、Markdown 改成 Slidev。
- 快速生成技术分享、课程、答辩、汇报型幻灯片骨架。
- 帮用户补全 `slides.md`、脚本和基本目录。

## 前置条件

- Node.js 建议 `18+`。
- 包管理器可用 `npm`、`pnpm` 或 `yarn`，默认按用户现有项目习惯处理。
- 本地需要可用浏览器用于预览。
- 中文项目优先准备支持 CJK 的字体，避免导出后乱码。

## 创建新项目

推荐直接初始化：

```bash
npm init slidev@latest
```

如果需要手工落盘，至少创建：

```bash
mkdir my-presentation
cd my-presentation
npm init -y
npm install @slidev/cli @slidev/theme-default
```

然后在 `package.json` 中补充脚本：

```json
{
  "scripts": {
    "dev": "slidev --open",
    "build": "slidev build",
    "export": "slidev export"
  }
}
```

## 第一份演示稿

默认先给用户一个可运行的 `slides.md`：

```markdown
---
theme: default
title: 中文技术分享示例
fonts:
  sans: Noto Sans SC
  serif: Noto Serif SC
  mono: JetBrains Mono
drawings:
  persist: false
transition: slide-left
---

# 欢迎使用 Slidev

- 适合技术分享
- 适合课程讲解
- 适合答辩汇报

---

# 第二页

这里开始放正式内容。
```

## 运行演示

```bash
npm run dev
```

也可以直接运行：

```bash
npx slidev
```

默认本地地址通常是 `http://localhost:3030`。

## 常用快捷键

- `Space` / `→`：下一步或下一页。
- `←`：上一步或上一页。
- `o`：总览模式。
- `f`：全屏。
- `g`：跳转到指定页。
- `Esc`：退出总览或全屏。

## 分页语法

用空行包住 `---` 分页：

```markdown
# 第 1 页

内容 A

---

# 第 2 页

内容 B
```

## Frontmatter 配置

第一页 frontmatter 控制整套演示：

```yaml
---
theme: seriph
title: 我的分享
info: |
  ## 简介
  一份中文 Slidev 演示
colorSchema: auto
class: text-center
background: /cover.png
drawings:
  persist: false
transition: slide-left
highlighter: shiki
exportFilename: my-slides
download: true
---
```

## 添加布局

常见布局写法：

```markdown
---
layout: cover
---

# 封面页

---
layout: two-cols
---

# 左栏

::right::

# 右栏
```

## 添加代码块

```markdown
```ts
interface User {
  id: number
  name: string
}
```
```

中文讲解时，优先控制单页代码长度，让观众能在一页内看完重点。

## 添加讲者备注

```markdown
# 系统设计

这里是观众可见内容

<!--
- 先讲背景
- 再讲方案
- 最后讲收益
-->
```

## 最佳实践

- 先给可运行项目，再逐页扩写。
- 每页只讲一个主要结论。
- 目录页、章节页、结论页优先单独设计。
- 中文内容优先缩句，不优先缩字号。
- 需要导出时尽早测试字体和图片。

## 常见错误

错误的分页写法：

```markdown
# 第 1 页
---
# 第 2 页
```

正确写法：

```markdown
# 第 1 页

---

# 第 2 页
```

错误的 frontmatter：

```yaml
---
theme:seriph
---
```

正确的 frontmatter：

```yaml
---
theme: seriph
---
```

## 输出格式

创建新项目时，优先给出：

- 项目目录结构。
- `slides.md` 初稿。
- `package.json` 脚本。
- 下一步操作：`npm run dev`、编辑内容、再执行导出。

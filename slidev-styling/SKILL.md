---
name: slidev-styling
description: 用中文指导用户在 Slidev 中使用 UnoCSS 和自定义 CSS 进行页面样式设计，处理品牌色、中文字体、卡片布局和响应式细节。适用于“我要改样式”“我要统一页面视觉”“我要在 Slidev 里做企业风格页面”等请求。
---

# Slidev 样式

样式的目标是让内容更清楚，而不是把每一页都做成海报。

## 何时使用本技能

- 需要统一字体、颜色、间距。
- 需要品牌风格页面。
- 需要卡片、指标块、响应式排版。

## UnoCSS 基础

```markdown
<div class="text-2xl font-bold text-blue-600">
  中文标题
</div>
```

优先用现成工具类，只有复用需求明确时才提炼新样式。

## 颜色体系

在 `uno.config.ts` 中管理品牌色更稳：

```ts
import { defineConfig } from 'unocss'

export default defineConfig({
  theme: {
    colors: {
      brand: '#2563eb',
    },
  },
})
```

## 字体

优先选择支持 CJK 的字体。在线字体不是默认选项，正式交付更要谨慎。

## 全局样式

把共性样式放进 `styles/index.css`：

```css
:root {
  --brand-primary: #2563eb;
}

.slidev-layout h1 {
  color: var(--brand-primary);
}
```

## 局部样式

页面临时修正可用：

```markdown
<style scoped>
h1 { color: #2563eb; }
</style>
```

不要把大量通用样式都散落到局部块里。

## 布局工具类

常用 `flex`、`grid`、`gap`、`justify-*`、`items-*` 来做页面结构。复杂布局优先抽到 layout 或组件。

## 自定义快捷类

当品牌卡片、章节块等会反复出现时，再考虑在 UnoCSS 中定义 shortcuts。

## 暗色模式样式

只有当演示确实要支持深浅切换时才投入精力。正式汇报通常固定一种视觉更稳。

## 动画

样式动画应服务内容，不应与点击动画、转场互相抢注意力。

## 响应式设计

Slidev 虽以演示屏为主，但仍需考虑不同分辨率和投屏设备。不要让页面只在自己电脑上好看。

## 常见模式

- KPI 卡片。
- 图文左右分栏。
- 章节页大标题。
- 统一页脚与品牌条。

## 最佳实践

- 中文排版优先行高和留白。
- 信息过多时优先拆页。
- 视觉规范优先写在全局，而不是每页硬调。
- 投屏前实测深浅配色对比度。

## 输出格式

输出时优先给：

- 样式应落在哪个文件。
- 是否需要 `uno.config.ts`。
- 哪些样式应全局管理，哪些仅局部使用。

---
name: slidev-magic-move
description: 用中文说明如何在 Slidev 中使用 Shiki Magic Move 展示代码演化、重构过程和前后对比。适用于“我要让代码平滑过渡”“我要按步骤展示重构”“我要做 before/after 代码动画”等请求。
---

# Shiki Magic Move

用它展示“代码如何变化”，而不是只展示两个静态版本。

## 何时使用本技能

- 讲重构过程。
- 讲 API 演进。
- 讲算法逐步完善。
- 讲同一段代码在多个状态下的变化。

## Magic Move 如何工作

Magic Move 会比较相邻代码块中的 token 变化，并对新增、删除、移动的部分做平滑过渡。

适合“局部变化明显、上下文基本连续”的代码。

## 基础语法

`````markdown
````md magic-move
```ts
const total = price * count
```
```ts
const total = price * count
const tax = total * 0.06
```
````
`````

## 分步示例

`````markdown
````md magic-move
```ts
function add(a, b) {
  return a + b
}
```
```ts
function add(a: number, b: number) {
  return a + b
}
```
```ts
function add(a: number, b: number): number {
  return a + b
}
```
````
`````

## 多步骤

步骤通常控制在 2 到 4 个状态。步骤过多时，优先拆页而不是把一切变化塞到同一组动画里。

## 结合行高亮

```markdown
````md magic-move {lines: true}
```ts {*|1|2}
const first = 1
const second = 2
```
```ts {*}
const result = first + second
```
````
```

## 高级选项

- `{at: 2}`：从第 2 次点击开始。
- `{lines: true}`：保留行高亮语义。
- 可结合其他页面动画，但不要让动画层级过多。

## 真实场景

- 类组件到函数组件。
- 旧接口到新接口。
- 伪代码到正式代码。
- 缺陷修复前后对比。

## 模式与技巧

- 每一步只表达一个变化。
- 尽量保持未变化部分稳定。
- 变化太大时先拆成多个中间状态。
- 可以先用普通代码块推导，再在关键处切到 Magic Move。

## 最佳实践

- 先确定讲解顺序，再写动画顺序。
- 中文讲解更需要控制步数，避免观众丢失上下文。
- 口播要与每一步变化严格对应。

## 常见错误

- 相邻状态差异过大，观众看不清。
- 一页动画步数过多。
- 本来适合双栏对比，却强行用 Magic Move。
- 把完整重写后的代码全部塞进动画，失去“演化”意义。

## 交互演练

正式交付前，用本地预览多点几次，确认每一步动画与讲解节奏一致，再决定是否需要拆页。

## 输出格式

输出时优先给：

- Magic Move 源码。
- 每一步表达的变化。
- 是否需要配合高亮、备注或拆页。

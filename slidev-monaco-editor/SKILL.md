---
name: slidev-monaco-editor
description: 用中文指导用户在 Slidev 中启用 Monaco Editor，实现可编辑代码、现场演示和运行型示例。适用于“我要现场改代码”“我要做交互式编程课件”“我要在幻灯片里运行 JS/TS 示例”等请求。
---

# Slidev Monaco Editor

Monaco 适合“边讲边改”的页面，不适合所有页面都开启。

## 何时使用本技能

- 现场改代码。
- 展示自动补全、类型提示。
- 需要在演示中直接运行 JS/TS 示例。
- 做课程、工作坊、代码演示页。

## 启用 Monaco Editor

可编辑代码块：

```markdown
```ts {monaco}
const greeting = '你好，Slidev'
console.log(greeting)
```
```

## Monaco Runner

可运行代码块：

```markdown
```js {monaco-run}
const list = [1, 2, 3]
console.log(list.map(n => n * 2))
```
```

只有在“运行结果本身有讲解价值”时才启用 runner。

## 配置选项

常用参数：

```markdown
```ts {monaco}{height:'300px'}
```

```js {monaco-run} {autorun:true}
```

```js {monaco-run} {showOutputAt:'+1'}
```
```

## Monaco 初始化配置

若需全局配置，在 `setup/monaco.ts` 中处理，例如主题、语言、额外提示。简单演示不需要为了“完整”而强行添加此文件。

## 类型定义

如果用户要讲解 TypeScript 类型系统、SDK 类型声明或自动补全，可在 Monaco 配置中额外注入类型定义。否则保持最小配置。

## 交互示例

适合的示例：

- 数组方法。
- 小型算法。
- API 响应处理。
- 组件状态更新。

避免放大工程级代码块。

## 运行型模式

常见模式：

- 单段代码运行。
- 修改参数再运行。
- 一页显示代码，下一步显示输出。

## 结合动画

可以与点击动画配合，但优先保持体验稳定：

- 先出现代码。
- 再出现输出。
- 最后再讲结果。

不要同时叠加过多动画和复杂 runner。

## 最佳实践

- 只在关键页面使用 Monaco。
- 页面内容要短，避免编辑器抢占视觉焦点。
- 正式演示前实测性能和运行结果。
- 中文输出可直接写中文，便于现场阅读。

## 限制

- 运行环境不是完整 Node 或完整浏览器沙箱。
- 大型依赖、复杂异步逻辑不适合现场跑。
- 低性能设备上大量 Monaco 页面会拖慢体验。

## 输出格式

输出时优先给：

- 哪一页需要 `monaco`。
- 哪一页需要 `monaco-run`。
- 是否需要 `setup/monaco.ts`。

# Slidev 深度定制

## 何时进入“定制层”

只有当以下情况出现时，才应从“现成主题/布局/组件”进入深度定制：

- 品牌视觉要求严格，现成主题不够。
- 你需要重复复用一套公司内部布局、页脚、封面、章节页。
- 你需要与现有前端组件、Vite 插件、Monaco 配置、UnoCSS 规则深度整合。
- 你在做长期维护的演示工程，而不是一次性稿件。

## 官方约定目录

官方推荐的目录结构包含：

- `components/`
- `layouts/`
- `public/`
- `setup/`
- `snippets/`
- `styles/` 或 `style.css`
- `index.html`
- `slides.md`
- `vite.config.ts`

这意味着 Slidev 的定制是“约定优于配置”的：目录名本身就是扩展点。

## 自定义布局

布局本质是 Vue 组件：

- 可以像普通 Vue 一样写逻辑与样式。
- 用 `<slot />` 放正文。
- 用具名插槽做双栏、多区块等复杂版式。

适合做：

- 公司封面页
- 章节页
- 演讲者介绍页
- 左图右文、双栏讲解、时间线页
- 统一页脚页码页头

如果只是“换颜色和字体”，不要急着写布局；优先主题和样式。

## 全局层

全局层适合放跨页持久元素：

- `global-top.vue`
- `global-bottom.vue`
- `custom-nav-controls.vue`
- `layouts/slide-top.vue`
- `layouts/slide-bottom.vue`

典型用途：

- 全局页脚
- 当前页码
- 品牌 Logo
- 导航按钮
- 跨页的动效装饰

## 组件化扩展

Slidev 能把 Vue 组件直接带入 Markdown，因此最值得组件化的是：

- 反复使用的内容卡片
- 统一风格的“结论块”“对比块”“风险块”
- Demo 容器、iframe 包装器、指标卡、时间线等

如果某段内容只是单页一次性使用，直接写 HTML/UnoCSS 可能更轻。

## 主题与 addon 的边界

官方文档给出的判断标准非常重要：

- 主题：聚焦“外观与默认体验”。
- addon：聚焦“可独立复用的能力扩展”。

优先写主题的情况：

- 你要统一视觉语言。
- 你要提供品牌化布局、默认样式、全局组件。

优先写 addon 的情况：

- 你要新增能力，而不是改外观。
- 你要贡献新的组件、布局、代码片段、代码运行器或工具配置。
- 这套能力希望跨多个主题复用。

## Vite / UnoCSS / Monaco / 其他底层配置

### UnoCSS

UnoCSS 是默认 CSS 引擎，适合：

- 快速写原子类
- 扩展 shortcuts
- 配合图标预设

### Vite

当你需要：

- 接入额外插件
- 处理 SVG/远程资源/静态资源
- 修改底层构建行为

才进入 `vite.config.ts`。

### Monaco

`setup/monaco.ts` 可做编辑器层定制，包括：

- 主题
- 类型补全
- 语言服务
- 行为增强

### 其他 setup

`setup/` 也是 Vue 实例、Shiki、KaTeX、Mermaid、自定义语法等扩展入口。

## 主题编写

官方建议使用生成器起步：

- `pnpm create slidev-theme`
- `npm init slidev-theme@latest`

主题可以提供：

- 全局样式
- 默认配置
- 自定义布局或覆盖现有布局
- 自定义组件
- UnoCSS / Shiki 等工具配置

注意：

- 不要把与外观无关且可独立复用的功能硬塞进主题。
- `package.json` 可声明最小 Slidev 版本与 `colorSchema`。

## addon 编写

官方建议用 addon 来承载更偏“能力”的扩展。addon 可提供：

- 自定义组件
- 新布局
- 新代码片段
- 新代码运行器
- UnoCSS / Vite 等工具配置

发布约定：

- 包名以 `slidev-addon-` 开头
- `keywords` 中包含 `slidev-addon` 和 `slidev`

## 定制层最佳实践

- 先验证现成主题能否满足 80% 需求，再写主题。
- 先验证主题是否只差几个布局和配置，再写 addon 或局部组件。
- 自定义结构时保持“内容层”和“视觉层”分离。
- 把跨页元素优先放全局层，而不是在每页重复复制。
- 把与品牌相关的参数抽成 `themeConfig`，降低后续换稿成本。

## 参考来源

- 官方中文文档：自定义、目录结构、编写布局、编写主题、编写插件、配置 UnoCSS、配置 Vite、配置 Monaco、全局图层  
  https://cn.sli.dev/custom/  
  https://cn.sli.dev/custom/directory-structure  
  https://cn.sli.dev/guide/write-layout  
  https://cn.sli.dev/guide/write-theme  
  https://cn.sli.dev/guide/write-addon  
  https://cn.sli.dev/custom/config-unocss  
  https://cn.sli.dev/custom/config-vite  
  https://cn.sli.dev/custom/config-monaco  
  https://cn.sli.dev/features/global-layers

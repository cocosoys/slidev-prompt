---
name: slidev-zh-expert
description: 系统化使用 Slidev 创建、改写、扩展和交付演示文稿的中文技能。适用于从零编写 slides.md、将现有 Markdown 或讲稿改造成 Slidev、设计技术演讲结构、配置代码演示与交互、接入主题和 addons、编写自定义布局和组件、导出与部署、以及排查资源路径或构建问题等场景。
---

# Slidev 中文专家

## 概览

用纯中文协助完成 Slidev 的全流程工作：选型、搭建、写作、进阶交互、定制扩展、主题与插件选用、导出部署，以及从优秀案例中反推可复用做法。

优先复用 Slidev 官方能力。只有当官方能力或现有主题、addons 不足时，才进入自定义布局、组件、样式、Vite、UnoCSS、Monaco 等扩展层。

## 默认行为

- 默认使用中文输出、中文注释、中文说明和中文示例提示词。
- 默认先判断任务属于哪一类：新建演示、改稿重构、进阶交互、视觉主题、插件扩展、导出部署、问题诊断。
- 默认给出可直接落地的 `headmatter`、目录结构、命令、frontmatter 或示例片段，而不是只给概念。
- 默认把技术演讲视为“内容结构 + 视觉层次 + 演示节奏 + 可交互代码”四件事同时设计。
- 默认提醒资源路径、构建导出、主题兼容性、远程资源和演讲者备注这些高频坑点。
- 默认能把“外部内容策展”纳入工作流，包括图片、插画、图标、音乐、音效、视频、网页嵌入和 Vue 组件接入。

## 任务路由

- 从零新建或重构 `slides.md`：先读 [references/authoring-syntax.md](references/authoring-syntax.md) 与 [references/showcase-patterns.md](references/showcase-patterns.md)。
- 需要代码演示、点击动画、演讲者模式、录制、导出、远程控制：读 [references/advanced-features.md](references/advanced-features.md)。
- 需要自定义布局、组件、样式、全局层、Vite、UnoCSS、Monaco、目录结构：读 [references/customization.md](references/customization.md)。
- 需要选主题、挑插件、比较社区方案、决定该写主题还是写 addon：读 [references/themes-addons.md](references/themes-addons.md)。
- 需要快速把握 Slidev 适用边界、项目骨架、命令入口和能力地图：读 [references/capability-map.md](references/capability-map.md)。
- 需要从别人优秀项目里提炼版式、流程或工程化做法：读 [references/showcase-patterns.md](references/showcase-patterns.md)。
- 需要帮用户寻找适配的网络图片、音乐、视频、插画、图标、网页内容或 Vue 组件并接入 Slidev：读 [references/content-sourcing.md](references/content-sourcing.md)。
- 需要直接套用封面图搜索模板、BGM 选择模板、Vue 组件嵌入模板、网页 demo 嵌入模板：读 [references/practical-templates.md](references/practical-templates.md)。
- 需要专门强化第一页封面设计、评估封面是否足够强、或设计符合不同演讲场景的首屏：读 [references/cover-design.md](references/cover-design.md)。
- 需要追溯官方与社区来源、补充外链、后续刷新知识：读 [references/source-map.md](references/source-map.md)。

## 标准工作流

1. 判断输入材料类型：主题、讲稿、已有 Markdown、已有 Slidev 项目、代码仓库、输出渠道、时长、受众。
2. 选交付形态：演讲稿型、教程型、发布会型、产品演示型、研究汇报型、课程讲义型。
3. 先定结构：封面、议程、分节页、核心内容页、总结页、Q&A/附录页。
4. 再定增强：代码高亮、Monaco、TwoSlash、Mermaid、LaTeX、动画、Rough 标记、绘图、演讲者备注。
5. 再定素材：图片、插画、图标、音乐、音效、视频、网页嵌入、Vue 组件来源及许可证。
6. 再定外观：内置布局、主题、themeConfig、自定义布局、自定义组件、UnoCSS 或全局样式。
7. 最后定交付：本地演示、远程分享、浏览器导出、CLI 导出、静态部署、PDF/PPTX/PNG/Markdown。

## 决策规则

- 如果诉求是“快速出片、少改样式”，优先选成熟主题和现成布局。
- 如果诉求是“统一品牌视觉”，优先用主题、themeConfig、全局样式和布局组合。
- 如果诉求是“增强功能而非外观”，优先 addon 而不是主题。
- 如果诉求是“讲解代码原理”，优先使用行高亮、Monaco、TwoSlash、代码组、`text-window` 一类布局。
- 如果诉求是“现场演讲体验”，优先考虑演讲者模式、备注、远程访问、录制、全局页脚、页码和导航控制。
- 如果诉求是“公开部署”，优先检查 `base`、`public`、相对路径、是否去掉备注、是否要生成 PDF 下载入口。
- 如果诉求是“找合适素材再接入”，先定内容功能位，再定许可证，再决定是远程引用、缓存打包，还是下载到 `public/`。
- 如果诉求是“把外部网页或 Vue 内容放进幻灯片”，优先判断是否能直接用 HTML/内置组件/自定义组件解决，只有必要时再做 addon 或 Vite 扩展。

## 交付约束

- 不把用户需求强行收缩成单一主题风格；先对齐内容目标，再决定视觉系统。
- 不在没有必要时引入额外依赖、复杂 build 配置或自定义主题工程。
- 不把 Slidev 当成静态 PPT 模板；应优先利用 Markdown、Vue 组件、代码、动画和 Web 能力。
- 不在未确认兼容性的情况下混用多个可能互相覆盖布局或样式的主题与 addons。
- 不把网络素材直接无脑塞进演示；应先检查用途、视觉契合度、版权要求、导出兼容性与离线可用性。

## 参考资料

| 主题 | 用途 | 参考 |
| --- | --- | --- |
| 能力地图 | 适用边界、命令入口、项目骨架、能力总览 | [capability-map](references/capability-map.md) |
| 写作与语法 | `slides.md` 结构、frontmatter、备注、代码块、MDC、LaTeX、图表、资源路径 | [authoring-syntax](references/authoring-syntax.md) |
| 进阶能力 | 动画、Monaco、TwoSlash、绘图、录制、演讲者模式、远程访问、导出 | [advanced-features](references/advanced-features.md) |
| 深度定制 | 目录结构、自定义布局、组件、全局层、Vite、UnoCSS、Monaco、主题与 addon 边界 | [customization](references/customization.md) |
| 主题与插件 | 官方主题、社区主题、addon 选型、何时写主题、何时写 addon | [themes-addons](references/themes-addons.md) |
| 优秀案例 | 官方 showcase、社区 talk 仓库、主题示例、模板仓库的可复用做法 | [showcase-patterns](references/showcase-patterns.md) |
| 外部资源接入 | 图片、插画、图标、音乐、音效、视频、网页嵌入、Vue 组件与许可证策略 | [content-sourcing](references/content-sourcing.md) |
| 实战模板 | 封面图搜索、BGM 选择、Vue 组件嵌入、网页 demo 嵌入的填空式模板 | [practical-templates](references/practical-templates.md) |
| 封面设计 | 第一页封面的结构规则、场景化策略、Slidev 实现方式与自检清单 | [cover-design](references/cover-design.md) |
| 来源地图 | 官方文档、仓库、主题、案例、学习资源链接汇总 | [source-map](references/source-map.md) |

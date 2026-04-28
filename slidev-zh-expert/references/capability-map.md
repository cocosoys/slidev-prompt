# Slidev 能力地图

## Slidev 最适合做什么

Slidev 特别适合以下场景：

- 技术演讲：代码、流程图、架构图、交互 Demo、讲解节奏都能在一个 Web 演示里完成。
- 教程课件：Markdown 易维护，代码块、点击动画、Monaco、注释与备注都适合教学。
- 内部分享：可以快速从已有 Markdown、README、方案文档重组为演示。
- 产品或方案演示：可直接嵌入 Vue 组件、网页、图表和自定义交互。
- 研究汇报：适合 LaTeX、Mermaid、结构化备注、导出 PDF 和静态部署。

## Slidev 的核心设计取向

基于官方“为什么选择 Slidev”与快速开始文档，可把它概括为：

- Markdown-first：先写内容，再逐步增强。
- Progressive：可以从单文件起步，需要时再进入主题、addon、自定义布局、组件和配置。
- Web-native：只要网页能做到的表现力，原则上都能进幻灯片。
- Developer-oriented：Shiki、Monaco、TwoSlash、Vite、UnoCSS、Vue 组件等能力让它天然偏向技术内容。

## 什么时候优先选 Slidev

- 需要版本管理、多人协作、审阅 diff。
- 需要把代码展示、注释、运行、对比、动画串成一条叙事链。
- 需要把“演讲内容 + 网页能力 + 构建部署”放进同一个工程。
- 需要一套既能现场讲、又能导出 PDF、还能部署在线的统一源文件。

## 什么时候不要强行用 Slidev

- 只有简单静态汇报、完全不需要交互、也不打算维护源码时，传统幻灯片工具可能更快。
- 需要高度复杂的排版模板、企业审批模板、强约束母版体系时，Slidev 可能需要更多自定义工作。
- 演示者不熟悉 Git、Node、前端构建，且后续无人维护时，要评估维护成本。

## 常用 CLI 入口

根据官方快速开始、CLI 与导出文档，日常最常用的是：

- `slidev`：启动开发服务器。
- `slidev slides.md`：用指定入口文件启动。
- `slidev build`：构建为可部署 SPA。
- `slidev export`：导出 PDF、PPTX、PNG 或 Markdown。
- `slidev format`：格式化 Slidev Markdown。
- `slidev --remote`：启用远程访问。
- `slidev --open`：启动后自动打开浏览器。

## 项目骨架

官方约定的最小可用骨架是：

- `slides.md`：默认入口。
- `components/`：自定义 Vue 组件。
- `layouts/`：自定义布局。
- `public/`：构建后仍有效的静态资源。
- `setup/`：Monaco、Vue、UnoCSS、Shiki 等 setup/hook。
- `styles/` 或 `style.css`：全局样式入口。
- `vite.config.ts`：深度扩展 Vite。

## 任务到能力的快速映射

- 写一套新幻灯片：语法、frontmatter、布局、主题。
- 把文稿改成技术演示：代码块、行高亮、点击动画、TwoSlash、Monaco。
- 做“边讲边演示”：Monaco Runner、嵌入网页/组件、演讲者模式。
- 做品牌化封面和章节页：主题、layout、themeConfig、全局层。
- 公开分享：`build`、`export`、`download`、`--without-notes`、托管配置。
- 解决路径/构建问题：`public/`、`base`、frontmatter 中相对路径失效、远程资源处理。

## 使用建议

- 把 Slidev 当成“演示工程”而不是“单个文件”，尤其在你要做品牌化、组件化、长期维护时。
- 先用内置布局和现成主题快速搭建，再决定是否进入自定义目录结构。
- 对技术演讲，优先利用代码能力；对品牌演讲，优先利用布局、主题和全局层。

## 参考来源

- 官方中文文档：快速开始、为什么选择 Slidev、目录结构、CLI、构建与部署、常见问题  
  https://cn.sli.dev/guide/  
  https://cn.sli.dev/guide/why  
  https://cn.sli.dev/custom/directory-structure  
  https://cn.sli.dev/builtin/cli  
  https://cn.sli.dev/guide/hosting  
  https://cn.sli.dev/guide/faq

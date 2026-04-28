# Slidev 进阶能力

## 点击动画体系

官方动画文档明确了 Slidev 的点击动画是“按步推进”的系统：

- `v-click`：一步后显示。
- `v-after`：跟前一个点击同时显示。
- `v-clicks`：给列表或表格子项批量挂点击。
- `v-switch`：在多个状态间切换。
- `.hide` 或 `hide`：到指定步数后隐藏。
- `at`、`'+1'`、绝对值：精确控制显示时机。
- `clicks` frontmatter：覆盖自动推断的总点击数。

适用建议：

- 讲结论递进、分点展开、代码推导时优先使用点击动画。
- 多元素协同时，先设计点击序列，再写内容。

## Motion 动画与页面过渡

Slidev 内置 `@vueuse/motion`：

- `v-motion` 可定义 `initial`、`enter`、`leave`。
- 可结合 `click-x` 系列变体实现“按点击推进的 motion”。
- `transition` frontmatter 可定义页间切换，如 `slide-left`、`fade`、`view-transition`。

适用边界：

- 内容型技术演讲：优先细腻、少量、服务于理解的动画。
- 不要把 `motion` 和复杂点击逻辑叠加过度，否则可维护性会迅速下降。

## 代码演示进阶

### Monaco 编辑器

适合现场改代码、展示差异、进行交互式解释：

- `{monaco}`
- `{monaco-diff}`
- `height:'auto'`

### Monaco Runner

适合展示可执行结果：

- `{monaco-run}`
- `autorun:false`
- `showOutputAt:'+1'`

### 行高亮

最适合“逐行解释”：

- `{2,3}`
- `{2-3|5|all}`
- `{hide|none}`

## 图解与标注

### 绘图与批注

绘图支持：

- 演示中即时标注
- 与演讲者模式协同
- 触控笔友好
- 可持久化到 `.slidev/drawings`
- 可通过 `drawings.enabled`、`presenterOnly`、`syncAll` 控制行为

### Rough 标记

`v-mark` 适合在关键字、公式、图示上做更像手写笔记的强调。

### Mermaid / PlantUML

适合架构图、流程图、时序图，优点是“内容可版本化、可 diff、可复用”。

## 演讲者模式与演示控制

根据用户界面与远程访问文档：

- `/presenter`：演讲者模式。
- `/overview`：总览视图。
- `--remote`：远程访问。
- `--remote=密码`：给演讲者模式加密码。
- `--tunnel`：通过 Cloudflare Quick Tunnel 暴露到互联网。

适用建议：

- 现场双屏：一屏观众视图，一屏演讲者视图。
- 远程分享：优先 `--remote`，必要时再加 `--tunnel`。
- 对公开分享，务必区分是否保留备注。

## 录制

Slidev 内置摄像头与录制能力：

- 摄像头画面可拖拽、缩放并保持位置。
- 可把摄像头嵌入视频，也可拆成独立文件。
- 适合课程录制、短教程和 demo 讲解。

## 内置组件与全局上下文

内置组件可直接提高表达效率，例如：

- `Arrow`
- `AutoFitText`
- `Link`
- `RenderWhen`
- `Toc`
- `Transform`
- `Tweet`
- `SlideCurrentNo`
- `SlidesTotal`

全局上下文和 composables 适合做高级控制：

- `$nav`
- `$slidev`
- `useNav()`
- `useSlideContext()`
- `useDarkMode()`

典型用途：

- 全局页码、页脚、隐藏条件。
- 在特定布局或特定页面启用某些组件。
- 针对 presenter/overview/slide 场景差异化渲染。

## 导出与交付

### CLI 导出

`slidev export` 支持：

- PDF
- PPTX
- PNG
- Markdown

注意事项：

- PDF/PPTX/PNG 导出依赖 `playwright-chromium`。
- PPTX 本质是图片化导出，文本不可选择。
- `--with-clicks` 可把同一页的点击步骤拆成多页导出。

### 浏览器导出器

新版官方文档提到浏览器内置导出 UI，可从导航栏或 `/export` 访问。

### 构建下载 PDF

可以在 headmatter 里用 `download: true`，构建时为站点带上 PDF 下载入口。

## 部署与托管

`slidev build` 后得到 `dist`：

- GitHub Pages：推荐用 Actions。
- Netlify / Vercel：需要 SPA rewrite。
- Docker：可用官方推荐镜像快速跑起来。

对部署到子路径的站点，要正确设置 `--base`。

## 进阶能力的使用原则

- 先让内容可讲，再让交互可炫。
- 代码演示优先服务于“理解过程”，不是为了把 IDE 搬进幻灯片。
- 录制、绘图、远程访问、浏览器导出都很强，但它们属于“交付层”，不应掩盖内容结构问题。

## 参考来源

- 官方中文文档：动画、行高亮、Monaco、Monaco Runner、用户界面、录制、远程访问、绘图与批注、Rough 标记、导出、构建时生成 PDF、组件、全局上下文  
  https://cn.sli.dev/guide/animations  
  https://cn.sli.dev/features/line-highlighting  
  https://cn.sli.dev/features/monaco-editor  
  https://cn.sli.dev/features/monaco-run  
  https://cn.sli.dev/guide/ui  
  https://cn.sli.dev/features/recording.html  
  https://cn.sli.dev/features/remote-access  
  https://cn.sli.dev/features/drawing  
  https://cn.sli.dev/features/rough-marker  
  https://cn.sli.dev/guide/exporting  
  https://cn.sli.dev/features/build-with-pdf  
  https://cn.sli.dev/builtin/components  
  https://cn.sli.dev/guide/global-context

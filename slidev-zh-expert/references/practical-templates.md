# Slidev 实战模板

## 这份模板怎么用

当用户不是要“了解原理”，而是要你直接给出一套可执行方案时，优先用这里的模板输出。

使用原则：

- 先补齐输入变量，再套模板。
- 模板中的占位符全部改成当前任务的真实内容，不要把方括号原样留给用户。
- 模板输出应直接面向交付，不要再额外讲一遍大道理。

---

## 模板 1：封面图搜索模板

### 适用场景

- 用户要做封面页、章节页、过场页、大背景。
- 用户说“帮我找几张图”“帮我找适合这个主题的背景”。

### 先补齐的变量

- 演示主题：例如 AI Agent、云原生、数学建模、产品发布
- 风格：极简 / 科技 / 学术 / 温暖 / 企业 / 暗色
- 用途：封面 / 章节 / 全屏背景 / 局部插图
- 画面要求：横版 / 留白 / 暗背景 / 抽象 / 实景 / 插画
- 许可证要求：可商用 / 免署名 / 可公开部署

### 搜索关键词生成公式

中文主题词先翻成英文，再套下面公式：

`主题核心词 + 场景词 + 风格词 + 画面词 + 构图词`

常用词池：

- 场景词：background, cover, presentation, keynote, hero
- 风格词：minimal, abstract, modern, cinematic, futuristic, clean
- 画面词：technology, network, cloud, dashboard, code, data
- 构图词：wide, dark, copy space, gradient, geometric

### 推荐输出模板

```md
## 封面图方案

- 用途：封面页
- 推荐站点（国外优先）：Unsplash / Pexels
- 推荐站点（国内优先）：摄图网 / 图虫创意 / 站酷海洛 / 包图网
- 推荐关键词 1：AI agent futuristic abstract background wide dark copy space
- 推荐关键词 2：cloud infrastructure modern technology background minimal blue
- 推荐关键词 3：developer workflow dashboard hero image clean dark
- 选择标准：
  1. 画面左侧或中间要有留白，便于压标题
  2. 避免人物面部过强，避免分散注意力
  3. 优先横版、高分辨率、大面积主色统一
- 许可证备注：优先选择可商用、免署名来源
- Slidev 接入建议：正式稿下载到 `public/covers/`
- 推荐文件命名：
  - `public/covers/cover-main-01.jpg`
  - `public/covers/cover-main-02.jpg`
```

### 接入模板

```md
---
layout: cover
background: /covers/cover-main-01.jpg
class: text-white
---

# AI Agent 平台架构演进

副标题写这里
```

### 快速筛图规则

- 封面图优先“可排版”，不是优先“最漂亮”。
- 如果标题很多，优先找低信息密度背景。
- 如果整套演示偏技术，优先抽象科技背景，不要大量真人素材。
- 如果用户在中国大陆且要稳定下载，先用国内站点找一轮，再决定是否去国外站点补风格图。

### 封面诊断模板

当用户已经有第一页，但效果一般时，按下面格式直接审：

```md
## 封面诊断

- 当前问题 1：标题层级不够强，第一眼焦点不明确
- 当前问题 2：背景信息量过高，文字可读性不足
- 当前问题 3：作者、时间、logo 与标题竞争注意力

## 优化建议

- 把标题压缩到 1 到 2 行，并提高字重与字号
- 背景改为低信息密度图片，或加深遮罩
- 作者/时间缩到次级层，logo 只保留可见度，不抢主标题

## 目标效果

- 3 秒内知道主题
- 10 米外仍能看清标题
- 和第一句话天然衔接
```

---

## 模板 2：BGM 选择模板

### 适用场景

- 用户要给录屏、发布会、介绍页、转场页配音乐。
- 用户说“帮我找配乐”“帮我配一个不违和的 BGM”。

### 先补齐的变量

- 使用方式：现场演示 / 录屏视频 / YouTube 发布 / 纯网页演示
- 氛围：沉稳 / 科技 / 激励 / 温暖 / 轻松 / 神秘
- 强度：无鼓点 / 轻鼓点 / 明显节奏
- 时长：15 秒 / 30 秒 / 60 秒 / 循环
- 许可证要求：可商用 / 可公开发布 / 是否接受署名

### 风格到搜索词映射

- 科技发布：technology corporate ambient upbeat
- 稳重讲解：minimal ambient piano soft corporate
- 产品演示：inspiring clean future business
- 转场短音效：whoosh transition click soft hit

### 推荐输出模板

```md
## BGM 方案

- 使用位置：开场 20 秒 + 封面停留页
- 推荐来源（国外优先）：Pixabay Music / YouTube Audio Library
- 推荐来源（国内优先）：爱给网 / 淘声网 / 新片场素材
- 风格关键词：technology corporate ambient upbeat
- 备选风格：minimal electronic clean future
- 选择标准：
  1. 前 5 秒要能快速建立氛围
  2. 不要有人声，不要抢讲解内容
  3. 适合循环或淡出
- 许可证备注：
  - YouTube 发布优先选 YouTube Audio Library
  - 通用演示优先选 Pixabay Music
  - 国内稳定下载优先选爱给网或新片场素材
- 本地接入路径：
  - `public/audio/intro-theme.mp3`
```

### Slidev 接入模板

简单版：

```html
<audio controls src="/audio/intro-theme.mp3"></audio>
```

如果只想在特定页出现控制器：

```md
---
layout: center
---

# 开场页

<audio controls src="/audio/intro-theme.mp3" class="mt-6 w-[420px]"></audio>
```

### 选曲规则

- 有旁白就不要强鼓点。
- 技术汇报优先氛围感，不优先“燃”。
- 真正用于 YouTube 发布时，优先官方可核验来源。
- 如果担心海外链接慢或失效，直接优先国内站内可下载素材并立刻本地化。

---

## 模板 3：Vue 组件嵌入模板

### 适用场景

- 用户说“帮我做一个卡片组件”“帮我把这个 Vue 内容加进幻灯片”“这一页想做成交互块”。
- 你判断简单 HTML 已经不够复用或逻辑稍复杂。

### 先补齐的变量

- 组件名称：例如 HeroCard, MetricPanel, TimelineItem
- 用途：封面卡片 / 指标块 / 流程卡 / 人物卡 / 风险卡
- 输入数据：标题、描述、图标、数字、标签、状态
- 是否需要交互：点击展开 / 悬浮 / 切换 / 纯展示

### 组件文件模板

```vue
<!-- components/HeroCard.vue -->
<template>
  <div class="rounded-2xl border border-white/10 bg-white/75 p-6 shadow-xl backdrop-blur dark:bg-zinc-900/75">
    <div class="text-sm uppercase tracking-[0.2em] opacity-60">{{ eyebrow }}</div>
    <h3 class="mt-2 text-3xl font-bold leading-tight">{{ title }}</h3>
    <p class="mt-3 text-base leading-7 opacity-80">{{ desc }}</p>
    <div v-if="tags?.length" class="mt-4 flex flex-wrap gap-2">
      <span
        v-for="tag in tags"
        :key="tag"
        class="rounded-full bg-black/5 px-3 py-1 text-sm dark:bg-white/10"
      >
        {{ tag }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  eyebrow?: string
  title: string
  desc: string
  tags?: string[]
}>()
</script>
```

### 幻灯片使用模板

```md
---
layout: center
---

<HeroCard
  eyebrow="Architecture"
  title="从单体到事件驱动"
  desc="把高耦合流程拆成可观测、可扩展、可回放的异步事件链。"
  :tags="['Event Bus', 'Retry', 'Observability']"
/>
```

### 何时不要写组件

- 只出现一次且没有逻辑时。
- 完全可以用 10 行以内 HTML + UnoCSS 搞定时。
- 用户只是要静态版式，不需要复用时。

---

## 模板 4：网页 demo 嵌入模板

### 适用场景

- 用户要把现成网站、系统页面、在线 demo、Figma、白板、BI 面板塞进 Slidev。
- 用户说“嵌入网页”“加一个 demo 页面”“把站点预览放进去”。

### 先补齐的变量

- demo 类型：公开网页 / 登录后系统 / SaaS 控制台 / 本地服务
- 是否允许 iframe：未知 / 允许 / 明确不允许
- 演示目标：实时交互 / 静态预览 / 录屏回放
- 是否需要离线：是 / 否

### 嵌入策略决策表

- 公开网页且允许 iframe：直接 iframe 或包装组件。
- 公开网页但不稳定：截图 + 链接。
- 登录态系统：录屏转视频优先。
- 本地服务：现场讲解可 iframe，本地录制优先视频兜底。

### 直接 iframe 模板

```md
---
layout: default
---

# Demo 预览

<iframe
  src="https://example.com/demo"
  class="mt-4 h-[520px] w-full rounded-2xl border-0 shadow-2xl"
/>
```

### 组件包装模板

```vue
<!-- components/DemoFrame.vue -->
<template>
  <div class="overflow-hidden rounded-2xl border border-black/10 shadow-2xl dark:border-white/10">
    <div class="flex items-center gap-2 bg-zinc-100 px-4 py-3 dark:bg-zinc-900">
      <span class="h-3 w-3 rounded-full bg-red-400"></span>
      <span class="h-3 w-3 rounded-full bg-yellow-400"></span>
      <span class="h-3 w-3 rounded-full bg-green-400"></span>
      <span class="ml-3 text-sm opacity-60">{{ title }}</span>
    </div>
    <iframe :src="src" class="h-[520px] w-full bg-white" />
  </div>
</template>

<script setup lang="ts">
defineProps<{ title: string; src: string }>()
</script>
```

在 `slides.md` 中：

```md
<DemoFrame title="实时仪表盘" src="https://example.com/dashboard" />
```

### 兜底方案模板

如果 iframe 不可用，输出应切换为：

```md
## Demo 接入方案

- 主方案：录屏转 MP4 后用 `SlidevVideo` 播放
- 兜底方案：关键页面截图 + 跳转链接
- 原因：目标站点存在登录态 / X-Frame-Options / CSP 限制
```

---

## 模板 5：素材版权记录模板

### 适用场景

- 用户要求可商用、可公开部署、可录屏发布。
- 你已经为演示筛过图片、音乐、插画、视频、图标，需要留下可回溯记录。
- 项目后续还会交给别人维护或复用。

### 使用原则

- 只记录你实际打算放进项目的素材，不要把所有搜索结果都记进去。
- 许可证结论只写你能从官方页面确认的内容。
- 如果某条资源的授权边界不够清楚，明确标注“需二次核验”。

### 记录表模板

```md
## 素材版权记录

| 类型 | 用途 | 来源站点 | 原始链接 | 作者/资源名 | 许可证摘要 | 是否需署名 | 本地路径 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 图片 | 封面图 | Pexels | https://www.pexels.com/photo/... | Photo by ... | 免费使用，可修改，适合 presentation | 否 | `public/covers/cover-main-01.jpg` | 已下载 |
| 音乐 | 开场 BGM | Pixabay Music | https://pixabay.com/music/... | ... | 免费使用，不强制署名 | 否 | `public/audio/intro-theme.mp3` | 已裁切前 20 秒 |
| 插画 | 章节页插图 | unDraw | https://undraw.co/illustrations/... | ... | 可免费用于商业与非商业项目 | 否 | `public/illustrations/section-ai.svg` | 已改主色 |
| 视频 | Demo 背景视频 | Pixabay Video | https://pixabay.com/videos/... | ... | 免费使用，需注意品牌/人物素材边界 | 否 | `public/videos/bg-loop.mp4` | 已转为 MP4 |
```

### 对用户输出模板

```md
## 版权与来源记录

- 我已把实际采用的资源整理成版权记录表，建议与你的 Slidev 工程一起保存。
- 对“免署名、可商用”判断明确的素材已标记清楚。
- 对仍需进一步确认的素材，我会在备注列写“需二次核验”。
```

### 存放建议

- 轻量项目：直接放在 `slides.md` 所在目录旁边，命名为 `ASSET_LICENSES.md`
- 稍大项目：放在 `docs/asset-licenses.md`
- 如果资源较多，可拆成 `docs/assets/images.md`、`docs/assets/audio.md`

---

## 模板 6：封面页与章节页视觉模板

### 适用场景

- 用户要快速做出“看起来不像默认模板”的封面和章节页。
- 你已经确定了主题，但还缺稳定的视觉骨架。

### 使用原则

- 封面页解决“第一眼识别度”。
- 章节页解决“结构切换感”。
- 同一套演示中，封面和章节页要共享同一色系、字重和留白逻辑。

### 模板 6A：深色科技封面

```md
---
layout: cover
background: /covers/cover-main-01.jpg
class: text-white
---

<div class="max-w-4xl">
  <div class="mb-6 inline-flex rounded-full border border-white/20 bg-white/10 px-4 py-1 text-sm tracking-[0.25em] uppercase">
    Engineering Talk
  </div>
  <h1 class="max-w-3xl text-6xl font-black leading-tight">
    AI Agent 平台架构演进
  </h1>
  <p class="mt-6 max-w-2xl text-xl leading-8 text-white/80">
    从单体流程到可观测、可扩展、可回放的多 Agent 编排系统
  </p>
  <div class="mt-10 text-base text-white/60">
    张三 · 2026
  </div>
</div>
```

适合：

- AI、云原生、平台工程、系统架构、开发者大会

### 模板 6B：极简学术封面

```md
---
layout: cover
class: px-16 py-12
---

<div class="h-full flex flex-col justify-between">
  <div class="text-sm uppercase tracking-[0.35em] text-slate-500">
    Research Report
  </div>

  <div>
    <h1 class="max-w-4xl text-5xl font-bold leading-tight text-slate-900">
      社交媒体行为预测模型与传播机制分析
    </h1>
    <p class="mt-6 max-w-3xl text-lg leading-8 text-slate-600">
      使用结构化特征、时间序列与情感信息评估内容传播表现
    </p>
  </div>

  <div class="border-t border-slate-200 pt-6 text-sm text-slate-500">
    数据科学小组 · April 2026
  </div>
</div>
```

适合：

- 课程汇报、研究报告、学术会议、内部正式汇报

### 模板 6C：章节页

```md
---
layout: center
class: text-center
---

<div class="mb-5 text-sm uppercase tracking-[0.4em] text-sky-500">
  Section 02
</div>
<h2 class="text-5xl font-extrabold leading-tight">
  系统架构设计
</h2>
<p class="mt-5 text-lg text-slate-500">
  从需求边界到事件流分层
</p>
```

### 视觉模板选择规则

- 想要“有发布会感”：优先深色科技封面。
- 想要“稳重正式”：优先极简学术封面。
- 想要整套结构更清晰：每个主章节都配章节页。

---

## 模板 7：录屏视频接入与导出模板

### 适用场景

- 用户要把本地录屏、产品 demo、浏览器操作过程、终端演示录屏放进 Slidev。
- 用户需要“现场可播 + 导出时也稳定”的方案。

### 先补齐的变量

- 视频来源：本地录屏 / 屏幕录像 / 产品演示视频 / 转场视频
- 使用位置：整页展示 / 局部展示 / 背景视频
- 是否自动播放：是 / 否
- 是否循环：是 / 否
- 是否需要封面图：是 / 否

### 文件组织模板

```text
public/
  videos/
    demo-login-flow.mp4
    dashboard-tour.mp4
  posters/
    demo-login-flow.png
    dashboard-tour.png
```

### Slidev 接入模板

#### 模板 7A：标准演示视频

```md
---
layout: default
---

# 登录流程演示

<SlidevVideo
  controls
  poster="/posters/demo-login-flow.png"
  class="mt-6 rounded-2xl shadow-2xl"
>
  <source src="/videos/demo-login-flow.mp4" type="video/mp4" />
</SlidevVideo>
```

#### 模板 7B：自动播放一次的开场视频

```md
---
layout: center
---

<SlidevVideo autoplay="once" controls poster="/posters/dashboard-tour.png">
  <source src="/videos/dashboard-tour.mp4" type="video/mp4" />
</SlidevVideo>
```

#### 模板 7C：背景视频思路

如果要做背景视频，优先：

- 减弱对比度
- 控制时长
- 保证文字层可读

更推荐做法是把视频放进容器区，而不是整页满屏自动播放。

### 导出与交付建议模板

```md
## 录屏视频交付建议

- 在线演示：直接使用 `SlidevVideo`
- 本地现场演示：视频与 poster 都落地到 `public/`
- PDF 导出：补一张关键帧截图，避免 PDF 中视频失效
- PPTX 导出：同样准备静态截图页作为兜底
```

### 兜底页模板

```md
---
layout: image-right
image: /posters/demo-login-flow.png
---

# 登录流程演示

- 在线版可播放视频
- 导出版使用关键帧截图
- 如需完整过程，请跳转在线演示链接
```

### 视频模板使用规则

- 重要讲解页不要同时放长视频和大量正文。
- 现场演讲优先“短视频 + 讲解”，不要把整段录屏丢给观众自己看。
- 对 PDF/PPTX 交付，必须准备截图兜底页。

---

## 模板 8：对用户的最终交付格式

当用户说“帮我找并接入”，优先按下面格式交付：

```md
## 资源与接入方案

### 1. 封面图
- 来源：Pexels（国外） / 摄图网（国内）
- 搜索关键词：cloud infrastructure modern dark background wide
- 文件建议：`public/covers/cover-main-01.jpg`
- 接入方式：frontmatter `background`

### 2. BGM
- 来源：Pixabay Music（国外） / 爱给网（国内）
- 风格关键词：technology corporate ambient
- 文件建议：`public/audio/intro-theme.mp3`
- 接入方式：`<audio controls src="/audio/intro-theme.mp3"></audio>`

### 3. Vue 组件
- 文件：`components/HeroCard.vue`
- 用途：封面摘要卡
- 嵌入代码：`<HeroCard ... />`

### 4. Demo 嵌入
- 方式：`DemoFrame.vue`
- 原始地址：`https://example.com/demo`
- 风险：若 iframe 被禁用，则切换到录屏视频方案
```

## 收尾规则

- 搜素材时，给出 2 到 4 个站点和 3 到 6 组关键词即可，不要堆太多。
- 接入建议必须落到具体路径和代码片段。
- 许可证结论只写你能确认的内容；模糊处要明确说“需二次核验”。
- 真要交付成品时，优先把资源下载到 `public/`，不要长期依赖外链。
- 对图片、音频、视频这些外部素材，尽量同时给出“接入方案 + 版权记录 + 导出兜底方案”。

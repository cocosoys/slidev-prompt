# 外部资源与内容接入

## 这份参考解决什么问题

当用户说：

- “帮我找几张适合这个主题的背景图”
- “帮我找能商用的配乐/音效”
- “帮我加一些 Vue 组件进去”
- “帮我把网页、视频、图标、插画塞进 Slidev”
- “帮我找一些网络素材并直接接入演示”

就应优先使用这份参考。

它关注两件事：

1. 去哪里找内容
2. 找到以后如何安全、稳定地放进 Slidev

## 总原则

- 先定用途，再找素材，不要先搜一堆图。
- 先定许可证，再下载或嵌入。
- 先定接入方式，再决定是远程引用、缓存打包、还是落地到 `public/`。
- 对会影响导出、离线演示和部署稳定性的素材，优先本地化。
- 如果用户在中国大陆或明确反馈国外站点打不开、下载慢、链接常失效，优先用国内站点。
- 对国内站点，要尽早识别“是否必须登录 / 实名 / 开会员 / 区分个人与企业授权”。

## 国内优先资源池

当目标是“更容易打开、下载更稳定、避免外链抽风”时，优先考虑下面这些中国站点。

### 图片 / 视频 / 音乐综合站

#### 摄图网

适合：

- 正版商用图片、背景图、视频、音乐一站式找齐
- 企业汇报、品牌提案、宣传类演示

已确认的信息：

- 站内视频页明确写有“摄图网享独家版权，商用有保障”
- 标注 `VRF授权协议`
- 下载页区分“个人使用 / 企业授权”
- 部分素材明确写“需单独付费购买”

使用建议：

- 如果用户强调“商用合规”，摄图网很适合做主资源池。
- 如果用户只是做个人演示，先确认是否需要企业授权版本。

#### 包图网

适合：

- 视频、音频、摄影图、插画、设计素材混合检索
- 营销页、科技页、文旅页、AI/企业宣传风格

已确认的信息：

- 首页直接覆盖视频、音频、摄影图、插画、字体、设计素材
- 明确提示需要绑定真实手机号完成实名认证
- 存在个人 VIP、企业 VIP 与版权授权区分
- 页面强调“手作原创，版权可溯”

使用建议：

- 包图网适合做“需要大量模板型素材”的项目。
- 如果用户只想快速下载几个资源，先提醒可能有登录、实名和会员门槛。

#### 图虫创意

适合：

- 图片、视频、音乐正版图库
- 偏摄影质量和品牌感的画面

已确认的信息：

- 首页明确写“正版商用图片视频音频素材库”
- 标注“Adobe Stock 中国区战略合作伙伴”
- 有图片、视频、音乐三大入口

使用建议：

- 当用户需要国内可访问、同时又想保留较高摄影质感时，图虫创意是很稳的备选。

#### 站酷海洛

适合：

- 图片、视频、字体、音乐的正规商业内容
- 偏设计行业、品牌行业、创意行业演示

已确认的信息：

- 首页直接提供图片、视频、字体、音乐四类入口
- 页面写有“在线超6亿版权内容”
- 站酷旗下品牌

使用建议：

- 如果演示需要“设计行业常见视觉素材 + 字体 + 音乐”，站酷海洛适合整站联动检索。

#### 新片场素材

适合：

- 视频演示、片头、BGM、宣传片段、录屏替代素材
- 更偏视频行业和创作人场景

已确认的信息：

- 官方关于页写明“新片场素材”提供一站式商用正版音视频素材交易
- 内容资产规模写有“超过3000万条视频素材、100万条音乐素材”
- 素材库协议页可见“音乐服务协议 / 视频授权协议 / 图片授权协议”

使用建议：

- 只要用户更偏“视频素材库”而不是“静态图库”，新片场素材应排在前列。
- 适合视频片段、转场、片头、产品宣传片风格演示。

### 音效 / 配乐 / 声音优先站

#### 爱给网

适合：

- 音效、配乐、视频、图片、图标混合找
- 中文站内快速搜“科技”“片头”“企业宣传”“转场音效”

已确认的信息：

- 首页直接有音效、配乐、视频、平面、图库等入口
- 站内明确区分“免费商用 (CC协议)”和“企业商用”
- 配乐、音效、视频、图片等都可以在同站找

使用建议：

- 当用户优先要声音素材，爱给网是国内最实用的入口之一。
- 如果是商业正式项目，要区分 CC 免费商用和站内付费企业商用素材。

#### 淘声网

适合：

- 音效、配乐、环境音、游戏音效、转场音效
- 需要先按许可类型筛再下载

已确认的信息：

- 首页写有“探索全球 1,000,000+ 声音资源”
- 明确展示 CC0、CC-BY、CC-BY-NC、Royalty-Free、Fair use、Public Domain 等许可说明
- 说明其聚合耳聆网、Freesound、looperman 等平台资源

使用建议：

- 当用户要“免费可商用音效”时，淘声网很适合做第一轮筛选。
- 但因为它是聚合搜索入口，最终仍要回到单条资源的具体许可判断。

### 图标优先站

#### 阿里巴巴矢量图标库 iconfont

适合：

- 中文互联网语境下最常用的图标下载与管理
- SVG / PNG / FontIcon / 项目协作

使用建议：

- 如果用户是国内项目，且要快速找图标并落到前端或 Slidev 中，`iconfont.cn` 应优先于很多国外图标站。
- 对单个图标的授权边界仍要按具体资源页判断，不要默认“全部完全免费商用”。

#### IconPark

适合：

- 统一风格图标
- 直接生成 Vue / React / SVG 图标组件

已确认的信息：

- ByteDance 官方 `IconPark` 仓库为 Apache-2.0
- 提供 Vue 图标、React 图标和 SVG 图标
- 支持 outline、filled、two-tone、multi-color 多种主题

使用建议：

- 如果用户明确要“Vue 组件式图标”接入 Slidev，IconPark 的优先级很高。
- 如果用户只是要搜大量中文语义图标，iconfont 搜索通常更顺手。

## 内容类型到来源的快速映射

### 照片 / 封面图 / 背景图

优先来源：

- Unsplash：高质量摄影，适合封面、大图背景、情绪图。
- Pexels：免费照片和视频，适合通用背景、人物、办公、科技、城市等。
- Pixabay：照片、插画、视频、音乐、音效一站式，适合快速配齐资源。
- Openverse：适合按开放许可证做更精细检索，也能搜音频。

### 插画 / 场景插图 / 科技感矢量图

优先来源：

- unDraw：简洁、统一风格、适合技术演示和产品介绍。
- Storyset：可换色、可导出 PNG/SVG、部分素材可动画化，适合说明性插画。
- Pixabay Illustrations / Vectors：补足通用图形与矢量需求。

### 图标

优先来源：

- Slidev 官方图标方案：通过 `@iconify-json/*` + Iconify 集合使用。
- Icônes / Iconify：用于搜集合名和图标名。
- 阿里巴巴矢量图标库 iconfont：中文项目和国内网络环境下优先级很高。
- IconPark：适合直接拿 Vue / SVG 图标组件。

### 音乐 / 音效

优先来源：

- YouTube Audio Library：对 YouTube 使用最稳，官方明确为 copyright-safe。
- Pixabay Music / Sound Effects：适合演示视频、背景音乐、音效。
- Free Music Archive：开放授权独立音乐，适合做更细粒度筛选。
- Openverse Audio：适合按 CC / Public Domain 做开放音频检索。
- 爱给网：国内音效、配乐和综合素材入口，适合先按中文关键词找。
- 淘声网：更适合按许可类型和声音类型做二次筛选。

### 视频 / 动图 / 网页片段

优先来源：

- Pexels Videos：免费高质量视频素材。
- Pixabay Videos：适合背景视频、抽象循环素材、自然/城市镜头。
- 网页片段：若目标就是网站或工具本身，优先 iframe、截图、录屏、或自定义 Vue 包装组件。
- 新片场素材：国内视频素材与音乐素材的重要入口。
- 摄图网 / 包图网：适合企业宣传、科技宣传、片头、背景视频。

## 各来源的使用边界

### Unsplash

官方许可证页说明：

- 图片可免费下载和免费使用。
- 可用于商业和非商业用途。
- 不需要许可，也不强制署名。
- 但不能把图片几乎原样拿去出售，也不能批量汇编成竞争性图片服务。

适合：

- 封面大图
- 演示背景
- 高质量情绪图

### Pexels

官方许可证页说明：

- 所有照片和视频都可免费使用。
- 不要求署名，但署名会被感谢。
- 可以修改。
- 不要转售未修改内容，不要暗示人物/品牌背书，不要重新分发到别的图库平台。
- 官方还明确提到可用于 website、app、presentation、blog、template。

适合：

- 幻灯片背景图
- 产品场景图
- 免费视频素材
- 需要“可商用 + 不想纠结署名”的普通场景

### Pixabay

官方 License Summary 说明：

- 内容可免费使用。
- 不强制署名。
- 允许修改和改编。
- 不能以“几乎原样的独立素材”方式出售或分发。
- 含有可识别商标、品牌、人物等时仍需谨慎。
- Pixabay 的 About 页显示其同时提供图片、插画、视频、音乐和音效。

适合：

- 想在一个站里把图、视频、音乐、音效一起找齐
- 快速补全演示资源包

### Openverse

Openverse 文档说明：

- 是开放许可媒体的搜索引擎。
- 提供 image 和 audio 两类主要媒体入口。
- 文档强调许可证信息可能不完全准确，使用前应再次核验具体作品许可。

适合：

- 需要 CC / Public Domain 精确筛选
- 需要同时搜开放图片和开放音频
- 学术、教育、开源内容场景

### unDraw

官方 license 页说明：

- 插画可免费用于商业和非商业项目。
- 不要求署名。
- 不得拿去做竞争性服务、打包分发，也明确禁止用于 AI/ML 训练。

适合：

- 技术演示中的产品流程插图
- 统一风格说明页
- 轻量封面 / 章节插画

### Storyset

Storyset 页面与条款显示：

- 插画可自定义颜色、背景、图层并下载 PNG/SVG。
- 免费商业使用通常需要署名。
- 如果不想署名，需要额外订阅其体系内的高级方案。

适合：

- 需要可换色插画
- 需要 SVG 或动画化插画
- 接受署名要求的项目

使用建议：

- 如果用户明确要求“免署名、可商用”，优先给 unDraw；Storyset 仅在用户接受署名或明确有订阅时再优先。

### YouTube Audio Library

YouTube 官方帮助页说明：

- Audio Library 中的音乐和音效是 royalty-free。
- 这些资源对 YouTube 平台是 copyright-safe。
- 可通过属性筛选区分“需要署名”和“不需要署名”。
- 对 YouTube 变现场景尤其稳。

适合：

- 录制后准备发布到 YouTube 的 Slidev 演示
- 需要官方平台安全边界的音乐与音效

### Free Music Archive

FMA 官方 about 页说明：

- 提供开放许可的原创独立音乐。
- 面向视频、播客、电影、游戏、App、商业项目等使用场景。

使用建议：

- FMA 不是“所有音乐都同一许可证”，应逐曲核验授权条款。
- 适合对风格和作者更挑剔的项目。

## Slidev 中的接入方式

## 1. 远程图片 / 远程素材

官方“打包远程资源”文档说明：

- Markdown 中可直接使用远程图片 URL。
- 内置 `vite-plugin-remote-assets` 会在首次运行时将远程资源缓存到磁盘。

示例：

```md
![封面图](https://images.unsplash.com/...)
```

适用场景：

- 快速原型
- 先试视觉效果
- 暂时不落地文件

风险：

- 外链失效
- 网络波动
- 导出/离线不可控

## 2. 本地化到 `public/`

官方 FAQ 与远程资源文档都指向同一个稳妥结论：

- 对 frontmatter、组件 props、背景图、视频、音频等位置，优先放 `public/` 并使用绝对路径。

示例：

```md
---
background: /covers/hero.jpg
---
```

```html
<img src="/images/product-architecture.png" class="rounded-xl shadow-xl" />
```

```html
<audio controls src="/audio/intro.mp3"></audio>
```

适用场景：

- 正式交付
- 需要稳定构建
- 需要导出或离线演示

## 3. 视频接入

官方内置组件 `SlidevVideo` 可直接嵌入视频：

```md
<SlidevVideo controls autoplay="once" poster="/posters/demo-cover.png">
  <source src="/videos/demo.mp4" type="video/mp4" />
</SlidevVideo>
```

适合：

- 产品演示片段
- 背景视频
- 课程录屏片段

## 4. 音频接入

Slidev 官方没有单独的内置音频组件文档，但官方语法指南明确支持 HTML，组件指南明确支持 Vue 组件，因此标准 HTML 音频标签通常可直接使用。

这是基于官方“支持 HTML 与 Vue 组件”的推论：

```html
<audio controls src="/audio/bg-loop.mp3"></audio>
```

如果需要更细控制，建议封装成 `components/AudioPlayer.vue`。

实战建议：

- 不要默认 autoplay，浏览器经常阻止。
- 现场演讲背景音乐应提供显式开关。
- 对导出 PDF/PPTX，音频不会像在线演示那样正常发挥作用，因此音频主要服务在线演示和录屏。

## 5. 网页 / Demo / 第三方内容嵌入

可选路径：

- 直接 `<iframe>`
- 自定义 Vue 组件封装 iframe
- 录屏转视频
- 截图 + 链接跳转

示例：

```html
<iframe
  src="https://example.com/demo"
  class="w-full h-[480px] rounded-xl border-0 shadow-xl"
/>
```

适用建议：

- 如果嵌入站点有登录、跨域、反嵌入限制，优先录屏或截图。
- 如果需要和讲稿状态联动，优先写 Vue 包装组件而不是直接 iframe。

## 6. Vue 组件接入

官方组件文档说明：

- 可以直接在幻灯片中使用 Vue 组件。
- 组件可以来自内置组件、主题/addons 提供的组件、以及 `components/` 目录中的自定义组件。

最常用路线：

- 简单 UI：直接 HTML + UnoCSS。
- 稍复杂复用块：写 `components/*.vue`。
- 跨项目复用：考虑 addon。

示例：

```vue
<!-- components/HeroCard.vue -->
<template>
  <div class="rounded-2xl p-6 shadow-xl bg-white/80 dark:bg-zinc-900/80">
    <h3 class="text-2xl font-bold">{{ title }}</h3>
    <p class="mt-2 opacity-80">{{ desc }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps<{ title: string; desc: string }>()
</script>
```

在 `slides.md` 中：

```md
<HeroCard title="架构升级" desc="从单体到事件驱动的迁移路径" />
```

## 素材寻源工作流

1. 先问清楚内容位：封面、背景、插图、章节页、数据页、过场页、BGM、音效、嵌入 Demo。
2. 先定风格关键词：极简、科技、学术、温暖、卡通、深色、企业、开源、AI、云原生。
3. 再定许可边界：是否商用、是否允许署名、是否能公开部署、是否要放进仓库。
4. 再定接入方式：远程 URL、`public/` 本地化、`SlidevVideo`、`<audio>`、`<iframe>`、Vue 组件。
5. 最后再给出下载清单：文件名、来源 URL、许可证摘要、接入路径。

## 避免链接失效与下载失败的规则

- 如果只是临时预览，可先用远程 URL；只要进入正式稿，就优先下载到本地。
- 对图片、音频、视频，优先落地到 `public/`，不要长期依赖第三方外链。
- 对国内站点，先确认是否必须登录、实名、购买、企业授权，再开始批量选材。
- 对重要素材，找到后立刻保存“来源页链接 + 本地文件名 + 授权摘要”，不要等到最后再补。
- 对 iframe 类网页 demo，一开始就准备录屏或截图兜底，避免现场或导出翻车。
- 如果国外站点可访问但下载慢，先保留来源页，再把最终采用版本缓存到本地。

## 对用户输出时的推荐格式

当你为用户找素材时，优先输出这样的结构：

- 用途：封面 / 章节 / 背景 / 插图 / BGM / 音效 / Demo
- 推荐来源：站点名 + 原因
- 搜索关键词：中英混合关键词
- 许可证备注：是否商用、是否署名、是否需要二次核验
- Slidev 接入方式：远程引用 / 下载到 `public/` / 组件封装
- 推荐文件路径：例如 `public/covers/hero-01.jpg`

## 实战搜索策略

### 找封面图

- 国外优先：Unsplash / Pexels
- 国内优先：摄图网 / 图虫创意 / 站酷海洛 / 包图网
- 关键词使用：主题词 + mood + lighting + wide + minimal
- 选择有留白、可放标题的图，不要先看“漂亮”，先看“可排版”

### 找说明性插画

- 国外优先：unDraw / Storyset
- 国内优先：包图网插画 / 爱给网插画 / 摄图网插画
- 关键词使用：login, signup, cloud, developer, teamwork, ai, server, dashboard
- 如果整套演示都要统一风格，尽量一个来源用到底

### 找 BGM

- YouTube 发布优先：YouTube Audio Library
- 国外通用优先：Pixabay Music
- 国内通用优先：爱给网 / 淘声网 / 新片场素材
- 需要更开放授权检索：Openverse / FMA

### 找音效

- 国外优先：Pixabay Sound Effects / YouTube Audio Library
- 国内优先：爱给网 / 淘声网
- 只在转场、强调点、演示开始/结束使用，避免整场过度打扰

### 找图标

- 国外优先：Iconify / Icônes
- 国内优先：iconfont / IconPark
- 如果要直接接入 Vue 组件，优先 IconPark；如果要先搜后下载，优先 iconfont。

## 参考来源

- Slidev 官方中文文档  
  https://cn.sli.dev/guide/component  
  https://cn.sli.dev/guide/syntax  
  https://cn.sli.dev/features/bundle-remote-assets  
  https://cn.sli.dev/guide/faq  
  https://cn.sli.dev/builtin/components  
  https://cn.sli.dev/custom/  
  https://cn.sli.dev/custom/directory-structure
- 国内综合素材站  
  https://699pic.com/  
  https://ibaotu.com/  
  https://stock.tuchong.com/  
  https://www.hellorf.com/  
  https://www.xinpianchang.com/aboutus/aboutus  
  https://www.xinpianchang.com/aboutus/agreement?t=0
- 国内音频 / 音效站  
  https://www.aigei.com/  
  https://www.tosound.com/
- 国内图标站  
  https://www.iconfont.cn/  
  https://github.com/bytedance/IconPark
- 图片 / 视频 / 音频来源  
  https://unsplash.com/license  
  https://www.pexels.com/license/  
  https://pixabay.com/service/license-summary/  
  https://pixabay.com/service/about/  
  https://docs.openverse.org/api/reference/made_with_ov.html
- 插画来源  
  https://undraw.co/license  
  https://storyset.com/  
  https://storyset.com/illustration/open-source/pana/animate  
  https://storyset.com/terms
- 音乐来源  
  https://support.google.com/youtube/answer/3376882?hl=en-VC  
  https://freemusicarchive.org/about
- 图标来源  
  https://cn.sli.dev/features/icons  
  https://iconify.design/getting-started/  
  https://icon-sets.iconify.design/

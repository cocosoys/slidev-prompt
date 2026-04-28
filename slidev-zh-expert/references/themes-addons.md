# Slidev 主题与插件生态

## 主题和 addons 的基本模型

一个 Slidev 项目：

- 只能有一个主题
- 可以有多个 addons

它们都可以向项目贡献：

- 样式
- 组件
- 布局
- 配置

但主题更适合“视觉与默认体验”，addons 更适合“独立复用的功能扩展”。

## 如何使用主题

在 headmatter 中添加：

```md
---
theme: seriph
---
```

主题名可以是：

- 官方主题短名
- 完整 npm 包名
- 本地路径
- 作用域包名

如果项目中未安装，Slidev 会提示安装；也可以手动 `npm install`。

## 如何使用 addons

在 headmatter 中添加：

```md
---
addons:
  - excalidraw
  - '@slidev/plugin-notes'
---
```

这说明 addons 是项目级的能力增强入口。

## 官方主题

根据官方 `slidevjs/themes` 仓库与 Theme Gallery，官方主题至少包括：

- `@slidev/theme-default`
- `@slidev/theme-seriph`
- `@slidev/theme-shibainu`
- `@slidev/theme-bricks`
- `@slidev/theme-apple-basic`

实战建议：

- `default`：最稳妥的起点，适合先搭结构再调视觉。
- `seriph`：更偏内容型、叙事型与讲稿型。
- 其他官方主题：适合快速切换演讲调性，减少从零造轮子。

## 社区主题选型

从 Theme Gallery、GitHub Topics 与具体主题仓库，可以归纳出几类常见路线：

### 品牌风格型

- `slidev-theme-penguin`
- `slidev-theme-iodigital`

特点：

- 强烈视觉识别
- 常伴随 `themeConfig`
- 更适合品牌展示、产品发布、个人风格演讲

### 框架/技术圈层型

- `slidev-theme-vuetiful`
- `slidev-theme-geist`

特点：

- 主题风格和技术社区气质绑定
- 对代码演示、Cover、Section、Video、SFC 等布局支持较强

### 学术/专业报告型

- `slidev-theme-academic`
- `slidev-theme-hep`
- `slidev-theme-frankfurt`

特点：

- 更适合课程、学术汇报、研究报告
- 往往更强调目录、脚注、稳定排版与正式感

### 轻量装饰型

- `slidev-theme-light-icons`
- `slidev-theme-dracula`
- `slidev-theme-unicorn`

特点：

- 主要解决“默认主题不够有风格”的问题
- 切换成本低，适合快速增强视觉完成度

## 社区主题的可复用观察

### `slidev-theme-vuetiful`

该主题 README 展示了几个有价值的设计思路：

- 默认布局就支持更灵活的 grid。
- 用 `titleRow` 把标题与内容分离，提升复杂内容页的版面控制力。
- 用 `cols` 快速定义左右栏比例。
- 为 Cover、Section、Video、SFC 等高频场景提供语义化布局。
- 通过细腻动画而不是夸张动效提升完成度。

### `slidev-theme-penguin`

该主题 README 与示例文件体现了另一种成熟路线：

- 用 `themeConfig` 管理页眉 Logo、活动 Logo、社交信息等品牌参数。
- 提供 `intro`、`presenter`、`new-section`、`text-image`、`text-window` 等强语义布局。
- 用 `reverse: true`、`::window::` 这类设计降低复杂页的手写成本。
- 主题示例本身就是一份高质量“布局说明书”。

## addon 选型

官方文档示例里直接出现过：

- `@slidev/plugin-notes`
- `excalidraw`

社区生态中可见的 addon 示例包括：

- `slidev-addon-fancy-arrow`

选 addon 的规则：

- 如果你要增加“能力”而不是“皮肤”，先找 addon。
- 如果一个能力会跨多个主题复用，不要把它硬写进主题。
- 如果只是局部演示效果，先判断内置组件与自定义组件是否已经足够。

## 主题 / addon / 自定义三选一

- 只想换风格：先选主题。
- 想加能力：先选 addon。
- 想做项目专属且生态里没有成熟方案：再做自定义布局、组件或自己写主题/addon。

## 选型时的高频问题

- 是否需要品牌 Logo、页脚、演讲者介绍页？
- 是否需要双栏、图文、窗口模拟、章节页这些语义化布局？
- 是否要兼顾学术报告与技术代码演示？
- 主题是否依赖额外插件或 Vite 配置？
- 导出 PDF/PPTX 后视觉是否稳定？

## 参考来源

- 官方中文文档：主题和插件、编写主题、编写插件  
  https://cn.sli.dev/guide/theme-addon  
  https://cn.sli.dev/guide/write-theme  
  https://cn.sli.dev/guide/write-addon
- 官方主题合集与官方主题仓库  
  https://sli.dev/resources/theme-gallery  
  https://github.com/slidevjs/themes
- 社区主题与仓库  
  https://github.com/LinusBorg/slidev-theme-vuetiful  
  https://github.com/alvarosabu/slidev-theme-penguin  
  https://github.com/iodigital-com/slidev-theme-iodigital  
  https://github.com/topics/slidev

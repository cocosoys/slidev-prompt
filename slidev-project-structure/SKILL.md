---
name: slidev-project-structure
description: 用中文说明 Slidev 项目结构、配置文件、资源目录和扩展点，帮助用户搭建可维护的演示仓库。适用于“Slidev 项目目录怎么组织”“组件/布局/图片该放哪”“我要把演示做成长期维护项目”等请求。
---

# Slidev 项目结构

把 Slidev 项目组织成可维护仓库，而不是把所有内容都堆进一个 `slides.md`。

## 何时使用本技能

- 演示内容会长期维护。
- 需要加入组件、布局、样式、代码片段。
- 需要多人协作或持续部署。
- 需要解释“哪些文件该放哪里”。

## 标准项目结构

```text
my-presentation/
├─ slides.md
├─ package.json
├─ public/
│  ├─ images/
│  └─ logos/
├─ components/
├─ layouts/
├─ pages/
├─ styles/
│  └─ index.css
├─ setup/
│  ├─ main.ts
│  ├─ monaco.ts
│  └─ shiki.ts
├─ snippets/
├─ vite.config.ts
└─ uno.config.ts
```

## 核心文件

- `slides.md`：主入口与全局 frontmatter。
- `package.json`：依赖与脚本。
- `public/`：图片、视频、Logo、导出附件。
- `styles/index.css`：全局样式与变量。
- `setup/`：Monaco、Shiki、Vue 插件或全局注册代码。

## 全局配置

第一页 frontmatter 可作为总控：

```yaml
---
theme: seriph
title: 项目结构示例
addons:
  - slidev-addon-excalidraw
colorSchema: auto
aspectRatio: 16/9
themeConfig:
  primary: '#2563eb'
highlighter: shiki
monaco: true
drawings:
  enabled: true
  persist: true
transition: slide-left
exportFilename: my-presentation
download: true
---
```

## 目录约定

- `components/`：跨多页复用的 Vue 组件。
- `layouts/`：封面、章节、双栏、品牌页等自定义布局。
- `pages/`：把大篇幅内容拆为多个 markdown 文件。
- `snippets/`：供代码块导入的真实代码片段。

中文项目建议文件名用 ASCII，例如 `chapter-1.md`、`cover.png`，避免跨平台路径问题。

## Vite 配置

当需要别名、静态资源处理或插件时，在 `vite.config.ts` 调整：

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  resolve: {
    alias: {
      '@': process.cwd(),
    },
  },
})
```

只在确有构建需求时改这里，不要把普通页面样式问题塞进 Vite。

## UnoCSS 配置

需要统一品牌色或快捷类时，在 `uno.config.ts` 中定义：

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

## 主题配置

需要主题级别定制时，优先用 `themeConfig`，其次再考虑 eject 本地主题。

```yaml
themeConfig:
  primary: '#2563eb'
  secondary: '#0f172a'
```

企业、课程、答辩场景若需固定页脚或 Logo，优先在主题或布局里一次性处理。

## 多文件演示

内容很长时，不要让 `slides.md` 变成几千行单文件。可拆分为：

- `pages/intro.md`
- `pages/architecture.md`
- `pages/demo.md`
- `pages/summary.md`

然后在主文件中按需要组织导入或复制整理。

## 生成文件 `.slidev/`

`.slidev/` 一般用于运行期或导出相关产物，例如 drawings。通常：

- 不手动写业务内容进 `.slidev/`。
- 可以加入 `.gitignore`。
- 需要保留批注时，再单独评估是否纳入版本控制。

## 最佳实践

- 让目录职责清晰，避免根目录堆素材。
- 样式、布局、组件分层管理。
- 先统一字体和品牌色，再批量写页面。
- 图片、视频、附件优先进入 `public/`。
- 大型演示优先按章节拆文件。

## 输出格式

解释项目结构时，至少给出：

- 推荐目录树。
- 每个目录的职责。
- 关键入口文件。
- 当前项目下一步最应该整理的 1 到 3 处结构问题。
